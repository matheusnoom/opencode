# OpenCode Config

Personal OpenCode configuration: `opencode.jsonc`, `cli.json`, theme, commands, plugins and skills.

## Install

1. Clone into the OpenCode config directory:

   ```bash
   git clone https://github.com/matheusnoom/opencode ~/.config/opencode
   ```

   If `~/.config/opencode` already exists, back it up or move it first.

2. Install [OpenCode](https://opencode.ai) and sign in with the provider used in `opencode.jsonc` (`opencode-go`). The config also expects a local proxy at `http://127.0.0.1:8787` — adjust `baseURL` if your setup differs.

3. Install the dependency, [Caveman](https://github.com/JuliusBrussee/caveman) (requires Node.js 22.13+):

   ```bash
   npx @caveman-ai/cli@latest
   caveman enable opencode
   ```

   Full install is fine. `caveman enable opencode` regenerates the plugin, skills and commands, and fixes absolute paths (`/home/<user>/...`) for the new machine. Run it even though copies are tracked in this repo.

4. Just connect your provider in the OpenCode TUI, or create `service.json` manually with your own password and `OPENCODE_API_KEY`. `service.json` is listed in `.gitignore` — never commit it.

5. Restart OpenCode.
