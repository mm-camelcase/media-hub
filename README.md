# media-hub

Video files used by project READMEs, served by GitHub Pages from the `gh-pages` branch. It holds two MP4s.

| | |
| --- | --- |
| **Status** | Live. Both videos open at the links below. |
| **Stack** | MP4 files, GitHub Pages |
| **Run it** | Nothing to run. These are video files. |
| **Check it** | No automated check. Compare `git ls-files videos` with the table below. |
| **For agents** | [`AGENTS.md`](https://github.com/mm-camelcase/media-hub/blob/gh-pages/AGENTS.md) |
| **Licence** | No licence file. |

## Videos

| Video | What it shows | Used by |
| --- | --- | --- |
| [k8s_devenv_mini.mp4](https://camelcase.club/media-hub/videos/k8s_devenv_mini.mp4) | A local Kubernetes development environment on minikube: setting it up, then running and debugging a Spring Boot service in it. | [k8s-devenv](https://github.com/mm-camelcase/k8s-devenv) |
| [remote_devenv_mini.mp4](https://camelcase.club/media-hub/videos/remote_devenv_mini.mp4) | A remote workspace in OpenShift Dev Spaces: starting it, then running and debugging a service from the browser IDE and from a local VS Code. | [k8s-remote-devenv](https://github.com/mm-camelcase/k8s-remote-devenv) |

## Work on it

```bash
git ls-files videos
```

There is no build and no test. The list this prints must match the table above.

Coding agents: read [`AGENTS.md`](https://github.com/mm-camelcase/media-hub/blob/gh-pages/AGENTS.md) first. It has the rules for adding, moving and publishing files.
