# Reelday Privacy Policy

Last updated: 2026-12-08

## Overview

Reelday is a command-line tool that runs in your environment to research topics, draft and render short-form videos, and optionally interact with third-party platforms. It does not provide a hosted account service. This policy describes information handled by Reelday and what happens when you enable integrations.

## Information handled

Depending on the features and configuration you use, Reelday may handle:

- Topics, search parameters, public posts, replies, feed entries, and other source material retrieved from configured RSS feeds or supported APIs.
- Prompts, scripts, captions, titles, tags, video files, thumbnails, and media or music you provide.
- Job status, review approvals, publishing results, and YouTube analytics stored for the local workflow.
- Configuration values and credentials, including API keys and OAuth tokens that you provide through environment variables or local token files.

Reelday stores job data and workflow records in local files and the configured SQLite database. Locations are configurable; common defaults include the `runtime`, `jobs`, `outbox`, and `review` folders. The software does not intentionally transmit this locally stored information to the project maintainer or operate a telemetry or advertising service.

## Information sent to third parties

Information is sent to a third party only when needed for a feature or integration you configure or explicitly use. Depending on your settings, recipients may include:

- RSS feed operators and supported social or video APIs when you discover or retrieve trends.
- The AI provider you configure. Prompts and source context may be sent to Google Gemini when configured; Ollama requests are sent to the Ollama server URL you configure, which may be on your own device or another server.
- YouTube, TikTok, Threads, or X when you authorize an integration, request analytics, or submit reviewed content using that platform's API.

Each third party processes information under its own terms and privacy policy. Network providers may also receive ordinary connection data such as your IP address. Review the recipient's policies before enabling an integration. Reelday does not sell personal information.

## Publishing and approvals

Publishing integrations may transmit the video, caption, metadata, and account authorization information required by the selected platform. Reelday's workflow requires review and approval before a publishing command is used. Platform handling, retention, visibility, and deletion of submitted content are governed by that platform.

## Credentials and security

Credentials and OAuth tokens are supplied and stored in your local environment according to your configuration. Anyone with access to those files, environment variables, or your device may be able to access them. Protect your device and backups, do not share credentials, and revoke them with the relevant provider if you believe they have been exposed.

## Retention and deletion

You control local retention. Remove generated files, job folders, review and outbox files, the configured SQLite database, and local token files when you no longer need them. Deleting local copies does not delete information already sent to a third-party service; use that service's controls or contact it for deletion requests.

## Children's privacy

Reelday is a developer tool, not directed to children. Do not use it in a way that violates applicable age requirements or the rules of a connected platform.

## Changes and contact

This policy may be updated when the software or its data practices change. For questions or privacy concerns, contact [conghiep1810@gmail.com](mailto:conghiep1810@gmail.com).