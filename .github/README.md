<!-- Generated from README.md by AceDataCloud/Index plans/plugin-readme-audit/render_channel_readmes.py. -->

# Face Transform for ComfyUI by Ace Data Cloud

> **Access limitation (2026-10-19):** the live Ace catalog marks Face Transformation `private=true`. This guide maintains existing authorized workflows only, without promising new-account access or a public service launch. Registry Active does not establish application entitlement. No new public promotion/package release is being published.

Analyze or transform faces using the action-specific image fields, then inspect the returned result or load its completed image URL. This independent package calls a hosted API; no local model or GPU is needed. Check your access and [current service pricing](https://platform.acedata.cloud/models?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=facetransformcomfyui_readme_en_pricing) before any paid action.

[简体中文](../docs/README.zh-CN.md) · [Ace Data Cloud](https://platform.acedata.cloud?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=facetransformcomfyui_readme_en_home) · [Issues](https://github.com/AceDataCloud/FaceTransformComfyUI/issues)


## Current version and install source

This source version is **0.1.2**. If a release is later approved, check [GitHub Releases](https://github.com/AceDataCloud/FaceTransformComfyUI/releases) for its versioned ZIP. The Registry section below retains the last verified **Active 0.1.0 on 2026-10-19**; that older ZIP does not contain this release's updated guide, examples or fixes. To use this version, install its GitHub Release ZIP, or select the exact **0.1.2** Registry release once it becomes Active. Do not substitute the initial nightly selection for a verified stable release.

To install the GitHub ZIP, stop ComfyUI and back up any existing node directory. Extract the ZIP contents into `ComfyUI/custom_nodes/face-transform/` without adding an extra nested directory, run `python -m pip install -r requirements.txt` there, then restart and refresh. Keep the API Token in the actual launch-process environment. A GitHub ZIP install is separate from a verified Registry/Manager stable installation.

## Install

Open the official [Face Transform Registry page](https://registry.comfy.org/nodes/face-transform), or search **Face Transform** in **Manager → Custom Nodes Manager**. Verify the exact Ace publisher/repository below; use **Ace Data Cloud** as a fallback if the service spelling does not return it. Select **Face Transform**, confirm publisher **acedatacloud** and source repository [`AceDataCloud/FaceTransformComfyUI`](https://github.com/AceDataCloud/FaceTransformComfyUI), then click **Install**. In **Select Version**, explicitly select the approved Registry stable release **0.1.0**. The normal dialog may initially highlight **nightly**; do not accept it for this stable-release tutorial. Keep dependency installation enabled. After **Restart Required**, restart ComfyUI and refresh the browser. Registry ID: `face-transform`.

![Actual Manager brand-search list](../docs/images/manager-discovery.png)

![Actual Manager enabled-state readback](../docs/images/manager-installed.png)

These are real **2026-10-16 Linux ComfyUI0.41.0** brand-search/installed-state screenshots, not a new service-term search or a paid request. See [sources and limits](../docs/screenshot-sources.json).

This Registry stable installation was verified on **2026-10-16 with original ComfyUI 0.41.0 on Linux CPU**. That test did not submit a generation or chat request. Newer host versions and each paid action require their own checks; model availability and price remain subject to the current service rules.

For local source testing, clone this repository into `ComfyUI/custom_nodes/FaceTransformComfyUI` and run `python -m pip install -r requirements.txt` in ComfyUI's environment, then restart. Native media loaders require ComfyUI 0.39.0 or newer. This package uses ComfyUI's existing image/audio/video libraries for decoding.

## Key and tool inputs

### Copy or create your API Token

On the **General Application** card, select **Create API Key** first if no key appears. Then click the copy button beside **API KEY**, or use **Manage Keys → Create** for a dedicated `ComfyUI` key. Check service access, expiry/Allowed APIs, Credits balance and current price first.

![Ace Applications: copy Token or Manage Keys](../docs/images/get-api-key-en.png)

![Ace Create Key dialog](../docs/images/create-api-key-en.png)

These masked **2026-10-08** Ace Console images are reused from SunoDify. The sample name `Dify tutorial` should be `ComfyUI` here; no credential was created for this guide. Configure only the Token string in the **actual process that launches ComfyUI** (`ACEDATACLOUD_API_KEY`), then restart. There is no Key widget in these nodes; never paste it into a prompt, JSON parameter, workflow or screenshot. An export in another terminal does not configure an already-running Desktop process.

1. Sign in to [Ace Data Cloud → Applications](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=facetransformcomfyui_readme_en_api_key). The page prepares the **General Application** card automatically.
2. Check that your account has access to this service. A service-specific key is limited to that service. If the **General Application** card has no key, select **Create API Key** first. Then click the copy button beside **API KEY**, or choose **Manage Keys → Create** for a separate key named `ComfyUI`.
3. Copy only the token string, without `Bearer ` or quotation marks. A platform management token is not the API key these nodes use. If you enable **Allowed APIs**, include every submission and task-query path used by your workflow. Check current pricing before a paid action. If the General Application balance is low, click **Top Up** on that card.

For a terminal launch, set the Token privately and start ComfyUI from that same terminal:

```bash
export ACEDATACLOUD_API_KEY='paste-your-private-token-here'
python main.py --cpu
```

Set `ACEDATACLOUD_API_KEY` (or `ACEDATACLOUD_API_TOKEN`) in the **ComfyUI process environment** and restart. Keep the key out of workflow JSON, screenshots, issues, and the repository.

Each Dify tool has its own node. The model and action selectors expose every fixed choice in the source YAML. Other fields appear as named text or confirmation widgets; leave one empty to omit it. `parameters_json` accepts the same API fields as an advanced JSON object. A nonempty widget overrides the matching JSON field; `(from JSON/default)` keeps a model/action supplied by JSON or the API default. Arrays and objects can be entered as JSON strings in their named widgets. Task lookup nodes also offer `task_id` and `wait_seconds`; batch lookup nodes offer `ids_json`. Contract validation happens before a request. Paid submissions are never retried after a connection failure; preserve an accepted task ID and inspect request history before paying again.

| Dify tool | Required fields in JSON | Model choices | Action choices |
| --- | --- | --- | --- |
| `face_transform` | — | — | `keypoints`, `beautify`, `age`, `gender`, `swap`, `cartoon`, `liveness` |

## First use and synchronous results

Import [01-configure-and-run.json](../examples/01-configure-and-run.json). For face keypoints, choose `keypoints` and set `image_url` (or `parameters_json` to `{"image_url":"https://your-host.example/authorized-image.png"}`). Use a real authorized public HTTPS image, then check the action's current price before running once. The example `{}` alone is incomplete.

This package has **no task-query endpoint/node**. Analyze, beautify, age, gender, cartoon and liveness actions return synchronous data or an image URL; inspect `result_json`/the returned media URL, then connect a completed image URL to Load Image. Action-specific required fields still apply. The `swap` API can accept asynchronous mode, but this package has no retrieval path for a pending swap; do not treat a task ID as a finished image or resubmit to poll. Check Console/request history or the service task interface for such a response.

## Troubleshooting

| Symptom | Action |
| --- | --- |
| Missing Key /401 | Configure the actual ComfyUI launch-process API Token and restart; a platform management Token is not an API Key. |
| 403 | Read the returned reason and check service entitlement, allowed paths, expiry or content restriction; do not blindly resubmit. |
| 429 | Wait for rate limits; keep any accepted task ID and avoid duplicate paid submissions. |
| Invalid JSON/model/input | Correct the named field according to the tool table; `{}`/example URLs are placeholders, not a complete paid request. |
| Submit timeout/5xx | Inspect request history/trace ID before another paid submission. |
| Unexpected result or media failure | Follow this service's synchronous/async section, confirm a completed real media URL where supported, and inspect Console. No result is fabricated from pending status. |

## Development

```bash
python -m unittest discover -s tests -v
python -m py_compile __init__.py client.py api_contracts.py nodes.py
```

`pyproject.toml` declares short Registry ID `face-transform`, publisher `acedatacloud`, and a 400×400 proportional resize of the [canonical Ace logo](https://cdn.acedata.cloud/assets/logo.png).

Disable auto-queue before paid chat, search or transformation requests. Check current access and price, run explicitly once, and inspect request history before resubmitting a timed-out request.
