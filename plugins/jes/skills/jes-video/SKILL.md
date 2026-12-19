---
name: jes-video
description: Make short Vietnamese product / sales videos on JES (jesvideos.com) with the user's own JES points. Use when the user asks to make a product video, sales video, ad clip or text/image-to-video with JES, to check JES points, or to see videos made on JES.
---

# JES video

JES makes short marketing videos for Vietnamese sellers. Everything is paid with the user's own JES points, at the same price as the JES website.
The live tool list and each tool's parameters (from the JES connection) are the source of truth; this file only sets the working rules.

## Workflow

1. `account_status` — balance, today's used points, the daily limit the user set, and what is left today.
2. `video_options` — what can be made now: `salesVideo` (kind `sales_video`: product ad from 1-3 product photos + a shot plan) and `video` (kind `video`: text / image to video, with models, ratios, resolutions, durations and per-second prices). `null` = not available now.
   - `sales_video` length: `seconds` is 10-60 in steps of 5 (default 15). Write one entry in `plan.shots` for every started 10 seconds (15 s = 2 shots, 30 s = 3, 60 s = 6). For another rhythm also pass `shotSeconds`: 1-6 whole numbers, each 4-10, adding up to `seconds`, one per shot.
3. Product photos: `upload_image` with `action: "start"` (contentType image/jpeg, image/png or image/webp, size in bytes) → PUT the bytes to `uploadUrl` → `upload_image` with `action: "finish"` and the `objectName` → use the returned `assetId`. The PUT needs the user's file and network access: ask for permission if your sandbox blocks it. If you cannot send the file, say so and suggest making the product video on the JES website; do not order a video without the photo.
4. `quote_video` — get the price (the quote lasts 10 minutes). **Show the user the points it costs and wait for an explicit OK.** Nothing is charged here.
5. Only after the user agrees: `create_sales_video` or `create_video` with that `quoteId`.
6. Wait a few minutes, then `video_status` with the same `kind` and `id`. Finished = `done` for `sales_video`, `succeeded` for `video`; `partial` = the video was made without the shots that failed; only those shots' points were refunded automatically (the user can reshoot them on the JES website). Give the user the `jesUrl` (watch on JES) and the `downloadUrl` (valid for 1 hour) if present. If there is a `note`, follow it.
7. `my_videos` lists recent videos with their `jesUrl`.

## Rules

- Never spend points without a quote the user agreed to in this conversation.
- Use the user's stated settings. For anything not stated use the defaults from `video_options`; never pick the highest resolution or the longest duration on your own.
- If a create call times out or you are not sure it worked, call it again with the **same** `quoteId` (it returns the original job and charges 0), or check `video_status` / `my_videos`. Never re-quote and order again.
- If a job fails, or points / today's limit run out, stop and tell the user. Do not start another paid job without the user's new OK. Failed jobs are refunded automatically.
- If points are not enough, tell the user to top up on the JES website. Never sell points or show payment links here.
- To disconnect, the user can click "Disconnect" in the Account page on JES.
