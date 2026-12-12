# Contributing to Basileous

Thanks for helping Basileous reach more apps. This guide covers fixing an existing port, requesting a new one, and building a port and adding it to the [basileoustheme](https://github.com/basileoustheme) org.

## Fixing an existing port

Spotted a wrong colour, a broken install step, or support for a newer app version missing?

- **Small fixes:** open a pull request on that port's repository.
- **Anything bigger or unclear:** open an issue on that repository first so we can agree on the approach.

Please include a screenshot of the before and after for any visual change.

## Requesting a port

Can't build it yourself? [Open a port request](https://github.com/basileoustheme/.github/issues/new?template=port-request.yml). Requests with the most 👍 reactions get picked up first.

## Building a new port

### 1. Check nobody else is on it

Search the [issues in the `.github` repo](https://github.com/basileoustheme/.github/issues) for the app's name. If there's an open request, comment on it to say you're taking it so work isn't duplicated.

### 2. Follow the palette

Use the colours below exactly. Don't add new colours; map the app's colour slots to the closest roles instead.

| Name | Dark | Light | Typical use |
|------|------|-------|-------------|
| Stain | `#150c0d` | `#f8f3f3` | Main background |
| Stain, darker | `#0b0708` | — | Sidebars, inactive panels |
| Stain, lighter | `#1e1214` | — | Raised surfaces, black in terminal palettes |
| Foreground | `#eee6e8` | `#1c1415` | Main text |
| Muted | `#958a8c` | `#6f6466` | Comments, secondary text, bright black |
| Oxblood | `#3f1820` | `#f2d0d6` | Selection, highlights |
| Blood | `#ff4d6d` | `#d6234a` | Accent, cursor, red |
| Absinthe | `#a6f26b` | `#3f7d08` | Green, strings, success |
| Gold | `#ffd166` | `#946500` | Yellow, warnings |
| Sapphire | `#6cb6ff` | `#1c66cc` | Blue, functions |
| Rose | `#ff6ac1` | `#c2288a` | Magenta, keywords |
| Glacier | `#4de8e0` | `#087a75` | Cyan |
| Amethyst | `#b48cff` | `#7c4ddb` | Purple, constants |

For a reference mapping, look at [basileous-ghostty](https://github.com/basileoustheme/basileous-ghostty) (terminal colours) and [basileous-vscode](https://github.com/basileoustheme/basileous-vscode) (editor syntax).

Style rules:

- Ship **both** Basileous Dark and Basileous Light.
- Sharp corners: set border radius to 0 wherever the app allows it.
- Name the variants `Basileous Dark` and `Basileous Light`.

### 3. Set up the repository

Create the repo on your own account, named `basileous-<app>` in lowercase with hyphens (for example `basileous-kitty`). It should contain:

- The theme files for both variants
- `README.md` with a one-line description, install steps, at least one screenshot of each variant, and a link to [basileous.com](https://basileous.com)
- `LICENSE` with the MIT licence

Use an existing port's README as a template.

### 4. Submit it

[Open a new port issue](https://github.com/basileoustheme/.github/issues/new?template=new-port.yml) with a link to your repository. We'll review it and may suggest changes.

### 5. Move it into the org

Once the port is approved:

1. We create `basileoustheme/basileous-<app>` and add you as a collaborator with write access.
2. You push your work to the new repo, keeping your commit history:
   ```sh
   git remote set-url origin https://github.com/basileoustheme/basileous-<app>
   git push -u origin --all
   git push origin --tags
   ```
3. Archive your original repo, or point its README to the new location.
4. We add the port to the list on the org page and on basileous.com.

You stay the maintainer of your port. You're welcome to publish it to the app's own store or marketplace, as long as the listing links back to the repository in the org.

## Code of conduct

Be kind and constructive. Critique the work, not the person.
