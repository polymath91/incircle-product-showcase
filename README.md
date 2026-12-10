![InCircle project banner](assets/banner.svg)

# InCircle

Neighborhood news and community media need a feed that serves local interests. InCircle is an independently developed and published Flutter Android application for regional news, short videos and community interaction.

[View the Android app on Google Play](https://play.google.com/store/apps/details?id=com.incircle.news)

## Implemented functionality

- The published Play Store listing describes local feeds, reels, sharing, direct messages and co-watching.
- Public portfolio materials describe account authentication, push notifications and cloud media delivery.
- Release candidate backend migration and feed work are described separately from the published experience.

## Technology stack

Flutter and Dart power the client. Public portfolio materials describe Firebase Authentication, Firebase Cloud Messaging and Cloudflare R2 media delivery. Supabase, PostgreSQL, Python and FastAPI appear in the public engineering and migration discussion.

## Architecture

```mermaid
flowchart LR
    A[Flutter Android client] --> I[Account authentication]
    A --> F[Local news and community feed]
    F --> M[Cloud media delivery]
    P[Push notifications] --> A
```

## Data and execution flow

Readers browse local content. The public rollout materials describe sign-in, cloud media for feed items and push updates. The diagram represents the public product boundary.

## Engineering decisions

The public architecture describes mobile experience, identity, media and notifications as distinct responsibilities. Private backend topology and the migration rollout are not established by the public materials.

## Repository structure

| Path | Responsibility |
| --- | --- |
| [`README.md`](README.md) | Public showcase |
| [`assets/banner.svg`](assets/banner.svg) | Original project artwork |

## Setup and limitations

The repository contains the public product showcase. The production client is available through the store listing. Release candidate backend changes remain separate from confirmed deployed features.

## Security and privacy

The publication contains public product information. Proprietary code, credentials, database schemas and deployment configuration stay private.

## Developer

Nihar Thatikonda · Applied AI and Software Developer

[GitHub profile](https://github.com/polymath91) · [Developer portfolio](https://nihar-thatikonda.pages.dev)
