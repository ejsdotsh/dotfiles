# My macOS Setup

## Overview

My first non-work Apple laptop was a 13" aluminum Macbook; this was in early 2009, just months before the 13" Pro was released in June of that year. As components failed, that laptop got upgrades to RAM, HDD, and even the mainboard.

In 2020, the HDD on my Macbook failed again, and I wanted something with replaceable parts, so I bought a [[Dell XPS]] that started as a [[Windows11 Pro machine with WSL2 and Ubuntu]]. I eventually installed Debian, replacing Windows, and then switched to [[EndeavourOS]] and settled on the [[Niri window manager]].

In 2021, I was gifted a 2018 13" MBP. Other than the `tab` key, the hardware still works, but there is no longer macOS support, so I will likely install [Arch Linux T2](https://github.com/t2linux/archiso-t2/releases/tag/2026.09.16) on it.

With the failure of my Dell XPS, I decided to lease a MacBook Pro (14-inch M5 Pro with 64GB Memory), for two years (similar to my phone's upgrade plan).

After `setup assistant` finishes, I update/upgrade the O/S and change some default settings, create an SSH key, and install [[Homebrew]].

This has been updated for macOS 27.2 Golden Gate.

## System Settings

Using Terminal.app, set the hostname, show `~/Library`, show the path and scrollbars, enable key repeat, install the Xcode CLI tools and generate an SSH key: 

```txt
sudo scutil --set ComputerName "skadi"
sudo scutil --set LocalHostName "skadi"
sudo scutil --set HostName "skadi"
defaults write com.apple.Preview ApplePersistenceIgnoreState YES
chflags nohidden ~/Library
defaults write com.apple.finder AppleShowAllFiles YES
defaults write com.apple.finder ShowPathBar -bool true
defaults write com.apple.finder ShowStatusBar -bool true
killall finder;
killall Finder;
xcode-select install
ssh-keygen
```

Create filesystems:

```txt

mkdir -p ~/.config
mkdir -p ~/{go,repo}

```

## Homebrew

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
echo 'eval "$(/opt/homebrew/bin/brew shellenv zsh)"' >> /Users/ej/.zprofile\
eval "$(/opt/homebrew/bin/brew shellenv zsh)"
brew update
brew upgrade
```

I use homebrew to install:

Formulae:

* age
* bat
* btop
* cue
* curl
* direnv
* fd
* ffmpeg
* fzf
* git
* gnupg
* go
* gopls
* helix
* imagemagick
* jq
* mole
* mtr
* nmap
* ollama
* pixi
* podman
* podman-compose
* poppler
* protobuf
* ripgrep
* rustup
* sevenzip
* sops
* starship
* syncthing
* tree
* typst
* typstyle
* wget
* yazi
* zinit

Casks:

* 1password
* brave-browser
* caffeine
* font-fira-code-nerd-font
* font-fira-mono-nerd-font
* font-fontawesome
* font-hack-nerd-font
* font-symbols-only-nerd-font
* font-ubuntu-mono-nerd-font
* ghostty
* logi-options+
* microsoft-excel
* microsoft-word
* obsidian
* onedrive
* visual-studio-code@insiders
* slack
 
## Configuration

### Fonts

```txt

❯ system_profiler -json SPFontsDataType | grep "family" | grep -i "nerd" | sort | uniq

    "family" : "FiraCode Nerd Font Mono",
    "family" : "FiraCode Nerd Font Propo",
    "family" : "FiraCode Nerd Font",
    "family" : "FiraMono Nerd Font Mono",
    "family" : "FiraMono Nerd Font Propo",
    "family" : "FiraMono Nerd Font",
    "family" : "Hack Nerd Font Mono",
    "family" : "Hack Nerd Font Propo",
    "family" : "Hack Nerd Font",
    "family" : "Symbols Nerd Font Mono",
    "family" : "Symbols Nerd Font",
    "family" : "UbuntuMono Nerd Font Mono",
    "family" : "UbuntuMono Nerd Font Propo",
    "family" : "UbuntuMono Nerd Font",

```

### age / SOPS

`mkdir -p ~/.config/sops/age`

### BTOP

### Helix

### Ollama

Researching models by use case.

From Brave search AI:
* General purpose (balanced speed/quality)
    * `ollama run qwen3.6:35b-a3b`
* High precision
    * `ollama run qwen3.6:35b-a3b-q8_0`
* Fastest inference
    * `ollama run lfm2.5:24b`
* Coding focus
    * `ollama run kat-coder-v2.5`
* Small & fast
    * `ollama run gpt-oss:20b`

From [[Clippings/Best Ollama Models for Apple Silicon 2026 16GB–128GB|Best Ollama Models for Apple Silicon 2026 16GB–128GB]]

```txt
* 64GB
    * Qwen3 32B Q5
    * (alternative) Mixtral 8x7B Q5
* Use cases
```
 
| Use Case | Best for 36GB Mac | Best for 64GB Mac | Best for 128GB Mac |
| --- | --- | --- | --- | 
| Coding (general) | Llama 3.1 8B | DeepSeek Coder V2 16B | Llama 3.3 70B |
| Coding (Python) | DeepSeek Coder V2 Lite | DeepSeek Coder V2 16B | DeepSeek Coder V2 236B |
| Long-form writing | Llama 3.1 8B Q8 | Qwen3 32B Q5 | Llama 3.3 70B Q5 |
| Chat / conversation | Mistral Small | Mixtral 8x7B | Llama 3.3 70B |
| Reasoning / math | Qwen3 14B | Qwen3 32B | Qwen3 32B |
| RAG / Q&A | Llama 3.1 8B + nomic-embed | Llama 3.1 8B + bge-large | Llama 3.3 70B + bge-large |
| Vision / multimodal | LLaVA 7B | Llama 3.2 Vision 11B | Llama 3.2 Vision 90B |
| Translation | Qwen3 14B | Qwen3 32B | Aya Expanse 32B |
| Summarization | Llama 3.1 8B | Qwen3 32B | Llama 3.3 70B |
| Code review | DeepSeek Coder V2 Lite | DeepSeek Coder V2 16B | Llama 3.3 70B |

* Example users
    * Indie Developer (Mac Mini M5 Pro 64GB, $1,699)
        * Coding: DeepSeek Coder V2 Lite (16B Q4, 10 GB)
        * Writing: Llama 3.1 8B Q8 (8.5 GB) for docs and emails
        * Always-on: both models stay warm with `OLLAMA_MAX_LOADED_MODELS=2`
        * Daily cost: $0 (vs $30–100/mo for Copilot + ChatGPT)
    * Privacy-Focused Professional (MacBook Pro M5 Pro 48GB, $2,500)
        * Primary: Llama 3.1 8B Q8 for general work
        * Sensitive: Qwen3 14B Q5 for legal/medical/financial docs
        * Travel: works offline on planes, in secure facilities
        * Inference runs locally; the app may still check for updates unless configured otherwise
        * General information, not legal, medical or financial advice; a qualified person decides
    * Researcher / ML Engineer (Mac Studio M5 Max 128GB, $2,499)
        * Primary: Llama 3.3 70B Q5 (49 GB) for quality
        * Specialized: Qwen3 32B Q4 for non-English research
        * Coding: DeepSeek Coder V2 16B
        * Vision: Llama 3.2 Vision 11B for paper figures
        * All four models loaded simultaneously
    * Family AI Server (Mac Mini M5 Pro 64GB, always-on)
        * Voice assistant: Llama 3.1 8B + Whisper + Piper
        * RAG: family document Q&A with embeddings
        * Coding help for family members via REST API
        * Power cost: ~$35/year
        * Replaces: ChatGPT Plus for 4 people = $1,000/year

#### My Current Ollama Model Selection

```txt
❯ ollama list | sort
NAME                              ID              SIZE      MODIFIED
embeddinggemma-2:740m             eaff2253e2ba    1.3 GB    2 days ago
gemma4:12b-mlx                    ded7a2735003    7.7 GB    3 hours ago
gemma4:26b-mlx                    f0fc7e0ae494    18 GB     2 days ago
gemma4:31b-mlx                    a22a363052da    19 GB     2 days ago
go-architect:latest               8c8c3e3ddad8    18 GB     2 days ago
mxbai-embed-large:latest          468836162de7    669 MB    2 days ago
nomic-embed-text-v2-moe:latest    ff9c2f10ef5e    957 MB    2 days ago
qwen2.5-coder:7b                  dae161e27b0e    4.7 GB    2 days ago
qwen3-coder:30b-A3B-q4_K_M        06c1097efce0    18 GB     2 days ago
qwen3-embedding:4b                df5bd2e3c74c    2.5 GB    4 hours ago
qwen3.8:27b-mlx                   5642e97495e1    18 GB     2 days ago
rnj-1:latest                      d20e29ab8d0f    5.1 GB    46 hours ago
```

* Chat
    * qwen3.8:27b-mlx
* Coding
    * qwen3-coder:30b-A3B-q4_K_M
    * qwen2.5-coder:7b
* Embedding
    * qwen3-embedding:4b

### Podman

### Rust

```txt

```

### Yazi

### VS Code

## References

* [t2linux wiki](https://wiki.t2linux.org/)
* [macOS Setup](https://sourabhbajaj.com/mac-setup/Homebrew/)
* <https://syntackle.com/blog/mac-setup-for-developers/>
* <https://www.taniarascia.com/setting-up-a-brand-new-mac-for-development/>
* <https://github.com/nicolashery/mac-dev-setup>
* <https://blog.starmorph.com/blog/yazi-terminal-file-manager-guide>
* <https://akoskm.com/a-full-stack-developers-guide-to-setting-up-a-new-macbook-pro/>

### Using Ansible

* <https://github.com/geerlingguy/mac-dev-playbook>
* <https://github.com/geerlingguy/pi-dev-playbook>
