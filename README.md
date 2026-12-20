# Joy

Joy is a Blender character project with five model files, separate texture maps, and a rigged animation variant. Open any `.blend` file from the `Model/` folder in Blender.

| Blender file | What's inside |
| --- | --- |
| [Joy.blend](Model/Joy.blend) | Base model with the navy striped outfit. |
| [Joy-1.blend](Model/Joy-1.blend) | Plain red outfit variant. |
| [Joy-2.blend](Model/Joy-2.blend) | Teal and gold patterned outfit variant. |
| [Joy-3.blend](Model/Joy-3.blend) | Bright mosaic outfit variant. |
| [Joy-4.blend](Model/Joy-4.blend) | A separate rigged variant with a looping animation. |

The `Texture/` folder contains 20 PNG maps for the character and outfit. Keep it alongside `Model/` when moving the project.

## GitHub commands

Install Git LFS and make sure your GitHub account has access to this private repo. On the first download:

```bash
git lfs install
git clone https://github.com/RISHABH12005/Joy.git
cd Joy
```

To pull updates from `main`, run these commands inside the cloned `Joy` folder:

```bash
git pull --ff-only origin main
git lfs pull
```

To push model or texture changes from your local `main` branch with write access:

```bash
git status
git add -- Model/ Texture/
git diff --cached --stat
git commit -m "Update Joy models and textures"
git push origin main
```

## Simplify settings

In **Render Properties → Simplify**, enable **Simplify**. Set **Viewport → Max Subdivision** from **3** to **0** for lighter editing. Set **Render → Max Subdivision** to **0** for a quick draft or **3** for the full-detail render. These caps do not change the modifiers on individual objects.
