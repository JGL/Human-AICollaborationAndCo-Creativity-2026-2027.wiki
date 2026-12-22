# Setup help

The full step-by-step guide is `readmes/collaborative_00_SETUP.md` in the course materials. This page is the short version.

## Which lane am I in?

    python tools/lane_check.py

| Lane | Computer | What runs where |
|---|---|---|
| A | Apple Silicon Mac, 16 GB or more | everything on your Mac |
| B | Windows or Linux with an NVIDIA card, 8 GB or more | everything on your PC |
| C | anything else | models in the browser, plus the class server |

Lane C misses nothing. Every session has a lane C route, and working in pairs is normal.

## Before week 1

1. Install LM Studio and download one model: `qwen/qwen3.5-4b` (lane C: skip the download).
2. Install uv and Git. uv downloads Python 3.12 for you, so you do not install Python yourself.
3. Get the course materials, make the environment (four lines, in the setup guide) and run `python tools/check_env.py`.
4. Make a GitHub account if you do not have one.

Stuck? Post in the unit's Slack channel with a screenshot of the error, or come at 0915 on Tuesday.
