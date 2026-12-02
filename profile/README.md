# Build with Agora

<p align="center">
  <a href="https://discord.gg/uhkxjDpJsN"><img src="https://img.shields.io/badge/Discord-Join_the_community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="Join the Agora Discord community"></a>
  <a href="https://recipes.agora.io"><img src="https://img.shields.io/badge/Recipes-Build_%26_share-C2410C?style=for-the-badge&amp;logoColor=white" alt="Explore Agora Recipes: build and share"></a>
  <a href="https://docs.agora.io/en/"><img src="https://img.shields.io/badge/Docs-Explore-0077B6?style=for-the-badge" alt="Explore Agora documentation"></a>
  <a href="https://github.com/AgoraIO/cli"><img src="https://img.shields.io/badge/Agora_CLI-Get_started-6D28D9?style=for-the-badge" alt="Get started with the Agora CLI"></a>
  <a href="https://github.com/AgoraIO-Conversational-AI/agent-quickstart-nextjs"><img src="https://img.shields.io/badge/Next.js-Start_building-171717?style=for-the-badge&amp;logo=nextdotjs&amp;logoColor=white" alt="Start building with the Next.js quickstart"></a>
</p>

Build real-time voice AI, video, and messaging experiences. Start with a Next.js voice agent, explore recipes, and share what you create with the community.

## Start building with Next.js

You'll need [Git](https://git-scm.com/downloads), [Node.js 22+](https://nodejs.org/en/download/), and [pnpm](https://pnpm.io/installation).

**Install the Agora CLI** — skip this if you already have it.

macOS / Linux:

```bash
curl -fsSL https://dl.agora.io/cli/install.sh | sh
```

Windows (PowerShell 7+):

```powershell
irm https://dl.agora.io/cli/install.ps1 | iex
```

Open a new terminal if `agora` isn't found. See the [CLI installation guide](https://github.com/AgoraIO/cli#install) for other options.

**Sign in, create your app, and check your setup:**

```bash
agora login
agora init my-demo --template nextjs
cd my-demo
agora project doctor --json
```

The CLI connects an Agora project and writes your app's local configuration. Then run:

```bash
pnpm install
pnpm dev
```

Open the local URL printed in your terminal and select **Start conversation**. Explore the [Next.js quickstart](https://github.com/AgoraIO-Conversational-AI/agent-quickstart-nextjs) to customize your agent.

### Prefer another platform?

[![Android quickstart](https://img.shields.io/badge/Android-176B3A?style=for-the-badge&logo=android&logoColor=white)](https://github.com/AgoraIO-Conversational-AI/agent-quickstart-android)
[![iOS quickstart](https://img.shields.io/badge/iOS-4F46E5?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/AgoraIO-Conversational-AI/agent-quickstart-ios)
[![Flutter quickstart](https://img.shields.io/badge/Flutter-0277BD?style=for-the-badge&logo=flutter&logoColor=white)](https://github.com/AgoraIO-Conversational-AI/agent-quickstart-flutter)
[![Python quickstart](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/AgoraIO-Conversational-AI/agent-quickstart-python)
[![Go quickstart](https://img.shields.io/badge/Go-007D9C?style=for-the-badge&logo=go&logoColor=white)](https://github.com/AgoraIO-Conversational-AI/agent-quickstart-go)

Follow each quickstart's README for platform-specific setup. Run `agora quickstart list` to discover available CLI templates.

## Build and share with Recipes

**[Explore Agora Recipes](https://recipes.agora.io)** for voice AI and RTC demos, source code, videos, and step-by-step guides you can build on.

Have something to share? Add your demo, integration, or guide to the catalog so other developers can learn from it. Your code stays in your own repository. Follow the [recipe contribution guide](https://github.com/AgoraIO-Community/agora-recipes/blob/main/CONTRIBUTING.md) to submit it for review.

## Connect and get help

- [Discord](https://discord.gg/uhkxjDpJsN) — ask questions, meet builders, and share your progress.
- [Documentation](https://docs.agora.io/en/) — product guides and API reference.
- Found a sample bug? Open an issue in that project's repository with reproduction steps and your SDK version. Leave credentials out of shared logs.

[All repositories](https://github.com/orgs/AgoraIO-Community/repositories) · [Archived projects](https://github.com/orgs/AgoraIO-Community/repositories?type=archived)
