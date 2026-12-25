# Credits

This page is for the main page of the games. Each game lists its own tools, sound and music in its own repository: [Eclipse Saga, Book One](https://github.com/jeffrey2leong/Eclipse-Saga-Book-One/blob/main/CREDITS.md) · [Eclipse Saga, Book Two](https://github.com/jeffrey2leong/Eclipse-Saga-Book-Two/blob/main/CREDITS.md).

## Created by

Jeffrey Leong ([@jeffrey2leong](https://github.com/jeffrey2leong)): concept, direction, design decisions and review.

## Tools

The tools behind the games and the pictures and clips on this page. Everything ran on my own laptop.

- [Claude Code](https://claude.com/claude-code) by Anthropic: research, game code and testing.
- [FastSD CPU](https://github.com/rupeshs/fastsdcpu) by Rupesh Sreeraman, with OpenVINO: runs the image model on an Intel processor or its built-in graphics.
- FLUX.3 Klein by Black Forest Labs: the image model that painted the pictures. The pictures in this repository and in the games are AI-generated.
- [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) by hexgrad (Apache 2.0 licence): the voice model that speaks the story lines, run on the laptop. The voices in the games are AI-generated.
- [LTX-Video](https://huggingface.co/Lightricks/LTX-Video) by Lightricks, run with OpenVINO on Intel Arc graphics: the living video clips. The living clips in the games are AI-generated.
- [Hunyuan3D-2](https://github.com/Tencent/Hunyuan3D-2) by Tencent, run with PyTorch on Intel Arc graphics: turns a painting into a 3D shape. The 3D models in the games are AI-generated.
- [three.js](https://threejs.org/) (MIT licence, a copy is in each game's `js/lib/three`): draws the 3D characters in the browser.
- [Whisper](https://github.com/openai/whisper) by OpenAI, in OpenVINO form, run on the laptop's NPU: listened to every spoken line to check it against the script.
- [PyTorch](https://pytorch.org/) with Intel GPU support, [OpenVINO](https://github.com/openvinotoolkit/openvino), [trimesh](https://trimesh.org/), [PyMeshLab](https://github.com/cnr-isti-vclab/PyMeshLab), [xatlas](https://github.com/mworchel/xatlas-python) and [OpenCV](https://opencv.org/): the tools behind the 3D models and their colours.
- [Pillow](https://python-pillow.org/): the pictures on the README pages.
- [FFmpeg](https://ffmpeg.org/): sound conversion.

## Sound

This repository holds no sound. All sound in the games is public domain (CC0 1.0). No credit is required; the sources are listed with thanks.

- **Battle music:** "Epic Boss Battle [Seamlessly Looping]" by Juhani Junkala, from [OpenGameArt](https://opengameart.org/content/boss-battle-music).
- **Music for towns, the map, journeys, shrines, towers and the four lands:** tracks from "Orchestral and World Music Pack" by Ragnar Random, from [OpenGameArt](https://opengameart.org/content/orchestral-and-world-music-pack). Book One uses six of them. Book Two uses five of those six, and five more for its four lands.
- **Effects:** chosen from "150 Combat Sound Effects" by Untamed Pixels, from [OpenGameArt](https://opengameart.org/node/195932), which collects CC0 sounds by Cosmo Myzrail Gorynych (CoMiGo's Bleeps and Bloops), Kenney (Impact Sounds, RPG Audio, Sci-fi Sounds), Kronbits (200 Free SFX) and lentikula (Basic, Druid and Healing Spell Impacts, Sci-Fi Weapon Shots). Each game uses 39 of them. The pack's own source list is kept in each game's `sound/SOURCES.txt`.
