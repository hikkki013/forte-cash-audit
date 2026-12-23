# Forte Cash Audit

Forte Cash Audit is a local computer-vision prototype that helps reviewers inspect videos of cash-handling operations. It finds moments that may warrant a closer look and returns timestamps, frames from the source video, and a short explanation of each flagged observation.

[Windows release](https://github.com/hikkki013/forte-cash-audit/releases/tag/v0.3.0) · [Russian documentation](README.ru.md) · [API reference](docs/API.md) · [Test report](docs/TESTING.md)

## My contribution

I developed the prototype end to end. I built the video-analysis pipeline using Python, PyTorch, and Grounding DINO, wrote the rules that combine visual detections over time, and connected the pipeline to a FastAPI service and a browser interface. I also packaged the Windows release, wrote the setup and judging instructions, and tested the workflow with automated checks and sample videos.

## How it works

1. Upload a MOV or MP4 file in the local web interface.
2. The analysis pipeline samples frames, detects relevant people and objects, and checks their positions and timing against rules for a configured camera view.
3. Review the results in the browser or retrieve them as JSON. Each flagged event includes a time range and supporting frames from the uploaded video.

The v0.3.0 report covers 33 checklist items. It runs 20 experimental visual checks and marks the remaining 13 items for manual review. A flag points the reviewer to relevant footage. How well a check works depends on the camera angle, visibility, and scene configuration.

## What I verified

The release record reports 217 passing Python tests, checks for both JavaScript interfaces, and a dependency check. I also tested local inference through the web API and documented successes, missed detections, and camera-angle limitations in the pilot notes.

[Release verification](CHANGELOG.md) · [Pilot observations](docs/PILOT.md) · [Checklist coverage](docs/RULE_COVERAGE.md)

## Run locally

On Windows, download the base package and the v0.3.0 update from the [release page](https://github.com/hikkki013/forte-cash-audit/releases/tag/v0.3.0). Follow the [setup guide](docs/UPDATE.md), run `Start-Forte.cmd`, then open [the local dashboard](http://127.0.0.1:8000/). Once installed, the analyzer runs locally.
