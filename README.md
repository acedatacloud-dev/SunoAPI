# A Suno API music job that survives a page refresh

A listener requests an instrumental, closes the tab, and comes back a minute later. Their player should find the same recording. This guide submits one song-generation request to the Ace Data Cloud Suno API, keeps the receipt, and uses that receipt to retrieve the finished tracks.

Published by Ace Data Cloud, this tutorial adapts the asynchronous job workflow from our engineering blog. It uses a receipt file so you can try the same sequence from two terminals. [Original article](https://platform.acedata.cloud/blog/suno-app-production-challenges-and-solutions?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=sunoapi_readme_source_blog)

## Submit the song once

Use Bash, curl, jq, and an Ace Data Cloud General application key with access to Suno generation and task lookup. Set `ACEDATACLOUD_API_KEY` in your environment. The generation request uses your account's Credits. [Suno API access and quickstart](https://github.com/AceDataCloud/SunoAPI#quickstart)

Run this in the directory where you want to keep the job. The subshell refuses to overwrite an existing `suno-job.json`, so running the same block twice from that directory does not submit a second song.

```bash
(
  set -e -o noclobber
  : "${ACEDATACLOUD_API_KEY:?Set your Ace Data Cloud application key first}"
  curl --silent --show-error --fail-with-body \
    'https://api.acedata.cloud/suno/audios' \
    --header "Authorization: Bearer $ACEDATACLOUD_API_KEY" \
    --header 'Content-Type: application/json' \
    --data '{
      "action": "generate",
      "model": "chirp-v6",
      "custom": false,
      "instrumental": true,
      "async": true,
      "prompt": "Warm electric piano and brushed snare for a late-night train scene. Steady pulse, sparse arrangement, room for spoken dialogue."
    }' > suno-job.json
  jq -er '.task_id | strings | select(length > 0)' suno-job.json
)
```

The printed `task_id` identifies this job. If submission was interrupted and the file has no task ID, check the application's task history before submitting again. A client timeout can occur after the service has accepted the request.

## Retrieve the finished tracks

From the same directory, run the following block. You can interrupt it, open another terminal with the same application key, and run it again. It only queries the saved job.

```bash
(
  set -e
  : "${ACEDATACLOUD_API_KEY:?Set the same application key used for submission}"
  task_id=$(jq -er '.task_id | strings | select(length > 0)' suno-job.json)
  body=$(jq -nc --arg id "$task_id" '{action: "retrieve", id: $id}')

  for ((attempt=1; attempt<=60; attempt++)); do
    result=$(curl --silent --show-error --fail-with-body \
      'https://api.acedata.cloud/suno/tasks' \
      --header "Authorization: Bearer $ACEDATACLOUD_API_KEY" \
      --header 'Content-Type: application/json' \
      --data "$body")

    if jq -e '.finished_at != null' <<< "$result" >/dev/null; then
      if ! jq -e '.response.success == true' <<< "$result" >/dev/null; then
        jq '.response.error' <<< "$result" >&2
        exit 1
      fi
      jq -er '.response.data[]?
        | select(.state == "succeeded" and (.audio_url | type) == "string")
        | select(.audio_url | length > 0)
        | [.id, .audio_url] | @tsv' <<< "$result"
      exit
    fi
    sleep 5
  done
  echo "Job still pending. Run this lookup again for $task_id." >&2
)
```

Each output row contains a **song ID** and its **audio URL**. One generation can produce multiple candidates. Store the song ID the listener chooses if you later want to extend or edit that recording. The task ID remains the identifier for looking up the original job. [Audio generation guide](https://github.com/AceDataCloud/SunoAPI/blob/main/docs/suno_audios_generation_api_integration_guide.md) · [Task lookup guide](https://github.com/AceDataCloud/SunoAPI/blob/main/docs/suno_tasks_api_integration_guide.md)

## Wire the receipt into a web app

Give each new creation a local job ID and store it with the signed-in user before submitting. Enforce uniqueness for that user's creation request so two clicks race to create only one job. Save the provider's `task_id` as soon as you receive it. A page refresh can then open the local job, query its saved task ID, and rebuild the player from the finished tracks.

Keep the application key on the server. If users expect saved songs to remain in their library, copy the selected audio to storage you control and associate that file with the song ID. A durable library can then serve the saved recording without running another generation.
