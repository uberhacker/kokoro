# kokoro
A quick way to install and execute Kokoro TTS, a lightweight, open-weight text-to-speech model.

## Compatibility
**Linux, MacOS and Windows (WSL 2)**

## Prerequisite
**Docker 29+**

## Installation
```bash
curl -LO https://raw.githubusercontent.com/uberhacker/kokoro/refs/heads/main/kokoro
chmod +x kokoro
mkdir -p ~/.local/bin
mv kokoro ~/.local/bin
```
Add `$HOME/.local/bin` to your PATH in .bashrc or .profile.

For example:
```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

## Usage
```bash
kokoro start|status|stop
```

## License
GPL-3.0+ - see [LICENSE](https://raw.githubusercontent.com/uberhacker/kokoro/refs/heads/main/LICENSE).
