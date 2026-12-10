# 3D Artifact Editor (agent skill)

An agent skill that gives every 3D artifact the same editor. A live WebGL viewport with Blender-style navigation sits on top, and a Properties panel with plain sliders sits below. **Copy Code** turns whatever the user picked into **three.js**, **GLSL**, a **Blender (bpy) script** or a **generative-AI prompt**.

It works with Claude Code, Codex and Gemini CLI: any agent that loads `skills/<name>/SKILL.md`.

**Live demo:** https://jannvier.github.io/3d-artifact-editor-skill/ (WebGL2 browser required)

> 한국어 설명은 아래에 있어요.

## What you get

- **Viewport**: real-time WebGL2 renderer with no dependencies. Drag to orbit, Shift+drag to pan, scroll or pinch to zoom. Front / Right / Top / Ortho / Home buttons, an axis gizmo, a grid floor and a soft contact shadow.
- **Properties panel**, nine tabs: Transform · Material · Face · Lighting · Camera · World · Motion · Timeline · Output.
  - Lighting: key / fill / rim lights, color temperature, exposure, view transform (Standard / Filmic / AgX), shadow opacity, softness and offset.
  - World: a live GLSL background (noise, domain warp, flow, film grain, vignette).
  - Motion: presets (wobble, bounce, turntable, breathe, float), squash & stretch, overshoot, follow-through, wiggle, camera moves (orbit, dolly in, crane, handheld).
  - Timeline: play, rewind, scrub, duration, hold, phase, easing, direction, 12/24/30/60 fps.
- **Output**: choose the target engine, and Copy Code copies that format plus a JSON dump of every value.
- **Interface settings** (gear icon): dark/light theme, Liquid Glass panel, bottom/right dock, three languages (Mixed · 한국어 · English) and five panel layouts (Stack, Side Tabs, Inspector, Focus, Cards).
- Undo / Redo / Reset All, a draggable split, and Safe Frame guides (1:1, 4:5, 9:16, 16:9).

## Install

```bash
git clone https://github.com/jannvier/3d-artifact-editor-skill.git
```

Link (or copy) `skills/3d-artifact-editor` into the skill folder your agent reads:

```bash
ln -s "$PWD/3d-artifact-editor-skill/skills/3d-artifact-editor" ~/.claude/skills/3d-artifact-editor   # Claude Code
```

```bash
ln -s "$PWD/3d-artifact-editor-skill/skills/3d-artifact-editor" ~/.agents/skills/3d-artifact-editor   # Codex / shared agents folder
```

Gemini CLI reads `~/.gemini/skills`, which you can point at `~/.agents/skills`.

## Try it without an agent

```bash
cd 3d-artifact-editor-skill/skills/3d-artifact-editor
```

```bash
python3 -m http.server 5131
```

Then open http://localhost:5131/preview/. `preview/index.html` is a small runner for the template's `.dc.html` format.

## Files

```
skills/3d-artifact-editor/
  SKILL.md              instructions the agent follows
  templates/Main.dc.html  the editor (template + WebGL engine + exporters)
  templates/canvas.json   artboard settings (760×960, fills the pane, opens focused)
  preview/index.html      local runner for the template
```

## Notes

- Requires WebGL2.
- The viewport uses a small hand-written WebGL2 renderer, not three.js. It follows a similar lighting model, so final renders in Blender or three.js will look close but not identical.

## 한국어

3D 아티팩트를 만들 때마다 같은 편집기를 띄워 주는 스킬입니다. 위에는 Blender처럼 돌려 볼 수 있는 3D 화면이 있고, 아래에는 슬라이더로 된 속성 패널이 있습니다. **Copy Code**를 누르면 고른 값이 three.js 코드, GLSL 셰이더, Blender 파이썬 스크립트, 생성형 AI 프롬프트 중 하나로 복사됩니다. Blender나 일러스트를 직접 다루지 않아도 슬라이더로 형태를 정하고, 그 값을 그대로 최종 작업에 넘길 수 있습니다.

- 설치: 위 `ln -s` 명령으로 쓰는 도구의 스킬 폴더에 연결합니다.
- 라이브 데모: https://jannvier.github.io/3d-artifact-editor-skill/
- 미리 보기: 스킬 폴더에서 `python3 -m http.server 5131`을 실행하고 http://localhost:5131/preview/ 를 엽니다.
- 기본 언어는 혼합(현업 용어는 영어, 일상어는 한국어)이고, 설정에서 한국어 / English로 바꿀 수 있습니다.

## License

MIT
