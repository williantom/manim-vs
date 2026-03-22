ManimGL vs Manim Community
==========================

This project is **ManimGL** (the 3Blue1Brown branch), not Manim Community.
When writing scenes for this repository, always target the APIs exported by::

    from manimlib import *

Do **not** write code for::

    from manim import *

unless you are explicitly creating a separate Manim Community script.

Core version differences
------------------------

The most common source of errors is mixing syntax from the two projects.

Quick mapping:

=========================== ==============================
Manim Community             ManimGL / this repo
=========================== ==============================
``from manim import *``     ``from manimlib import *``
``Create(mob)``             ``ShowCreation(mob)``
``MathTex(...)``            ``Tex(...)``
``Tex(...)``                ``Tex(...)`` or ``TexText(...)`` depending on intent
``GRAY``                    ``GREY``
``GRAY_A``                  ``GREY_A``
``GRAY_B``                  ``GREY_B``
``GRAY_C``                  ``GREY_C``
``GRAY_D``                  ``GREY_D``
``GRAY_E``                  ``GREY_E``
=========================== ==============================

Notes:

- In this repository, ``Tex`` is the standard LaTeX math mobject.
- ``TexText`` is the text-oriented LaTeX mobject often used for sentence-like LaTeX text.
- ``Text`` is normal text rendered through Pango and system fonts.
- ``ShowCreation`` is available in ``manimlib.animation.creation`` and is the direct replacement for many Community examples using ``Create``.
- Color constants in this codebase use British spelling such as ``GREY`` rather than ``GRAY``.

Recommended migration rules
---------------------------

If you are porting code from Manim Community into this repository, apply these rules first:

1. Change imports from ``manim`` to ``manimlib``.
2. Replace ``Create(...)`` with ``ShowCreation(...)``.
3. Replace ``MathTex(...)`` with ``Tex(...)``.
4. Replace ``GRAY`` and ``GRAY_*`` with ``GREY`` and ``GREY_*``.
5. Re-check text classes:

   - use ``Text`` for ordinary text
   - use ``Tex`` for math formulae
   - use ``TexText`` for text that should still go through LaTeX

6. Re-check command-line usage, because CLI flags and workflows differ between the two projects.

Platform notes: Windows vs macOS
--------------------------------

Most scene code can be shared across Windows and macOS, but local environment setup differs.

Windows
^^^^^^^

- Install ``ffmpeg`` and ensure it is on ``PATH``.
- Install a LaTeX distribution such as MiKTeX or TeX Live.
- Install this project with ``pip install -e .`` or install the package with ``pip install manimgl``.
- The default text font in this repo configuration is ``Consolas``, which is commonly available on Windows.
- Quote file paths in shell commands if they contain spaces.

macOS
^^^^^

- Install dependencies with Homebrew, typically ``ffmpeg`` and a LaTeX distribution.
- On Apple Silicon, extra native packages such as Cairo may be needed depending on the local environment.
- Font availability differs from Windows. If a script hard-codes a Windows-only font like ``Consolas``, consider replacing it with a font available on the target Mac.

Cross-platform scripting advice
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

To keep ``.py`` scene files portable across Windows and macOS:

- Prefer ``from manimlib import *`` and APIs shown in this repository's examples.
- Avoid hard-coding OS-specific absolute paths.
- Avoid assuming a specific installed font unless you control the machine.
- Keep LaTeX usage simple when possible, because TeX package availability can differ across systems.
- If a scene depends on external assets, use relative paths from the project root or from the scene file location.

Clear commands for a specific time point or time range
------------------------------------------------------

This fork includes preview-oriented commands for inspecting a specific time or a short time range.

Preview one exact time point
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Use:

.. code-block:: sh

    manimgl your_scene.py YourScene --preview-at 3.5

Meaning:

- Save one preview image near scene time ``3.5`` seconds.
- Add ``--preview-open`` to open the saved image after capture.

Example:

.. code-block:: sh

    manimgl example_scenes.py OpeningManimExample --preview-at 3.5 --preview-open

Preview a short time range
^^^^^^^^^^^^^^^^^^^^^^^^^^

Use:

.. code-block:: sh

    manimgl your_scene.py YourScene --preview-range 2,5 --preview-step 6

Meaning:

- Capture preview images inside the range from ``2`` to ``5`` seconds.
- ``--preview-step 6`` means save every 6th preview frame in that range.
- Increase ``--preview-step`` to reduce output volume.

Example:

.. code-block:: sh

    manimgl example_scenes.py OpeningManimExample --preview-range 2,5 --preview-step 6 --preview-open

Preview timeline window mode
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Use:

.. code-block:: sh

    manimgl your_scene.py YourScene --preview-timeline

Useful related options:

.. code-block:: sh

    manimgl your_scene.py YourScene --preview-timeline --preview-timeline-step 0.1 --preview-timeline-large-step 1.0

Loop a short section repeatedly
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Use:

.. code-block:: sh

    manimgl your_scene.py YourScene --preview-timeline --preview-loop --preview-loop-start 2 --preview-loop-end 4

Animation-number range instead of time range
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If what you want is not scene time but a subset of ``self.play(...)`` calls, use:

.. code-block:: sh

    manimgl your_scene.py YourScene -n 3

This starts from animation index 3.

To render only a small animation-number interval:

.. code-block:: sh

    manimgl your_scene.py YourScene -n 3,6

This starts at animation 3 and ends at animation 6.

This is often the clearest option when you know which ``self.play(...)`` segment you want to inspect.

Guidance for using an LLM to write ManimGL scripts
--------------------------------------------------

If you ask an LLM to generate a scene for this repository, give it explicit constraints so it does not produce Manim Community code by mistake.

Recommended prompt requirements
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Tell the model all of the following:

- Target repository: **ManimGL / 3b1b branch**.
- Import style must be ``from manimlib import *``.
- Use ManimGL APIs only.
- Use ``ShowCreation`` instead of ``Create``.
- Use ``Tex`` / ``TexText`` / ``Text`` correctly; do not use ``MathTex``.
- Use ``GREY`` naming, not ``GRAY``.
- Follow existing repository style from ``example_scenes.py``.
- Keep the scene cross-platform for Windows and macOS.

Suggested prompt template
^^^^^^^^^^^^^^^^^^^^^^^^^

.. code-block:: text

    Please write a ManimGL scene for the 3b1b/manim codebase.
    Requirements:
    - use `from manimlib import *`
    - do not use Manim Community APIs
    - use `ShowCreation`, not `Create`
    - use `Tex` / `TexText` / `Text`, not `MathTex`
    - use `GREY` constants, not `GRAY`
    - keep fonts and paths portable across Windows and macOS
    - follow the style used in `example_scenes.py`

Code style expectations for this repository
-------------------------------------------

When generating code for this repo, prefer these conventions:

- Import with ``from manimlib import *``.
- Define scenes as subclasses of ``Scene``.
- Put animation logic in ``construct(self)``.
- Use ``self.play(...)`` and ``self.wait()`` explicitly.
- Follow naming and composition patterns similar to ``example_scenes.py``.
- Use built-in constants like ``UP``, ``DOWN``, ``LEFT``, ``RIGHT``, ``BLUE``, ``GREY_B``, etc.
- Prefer existing animation names from this repository rather than Community-only names.
- If using text, be careful with fonts because availability differs by OS.

Checklist before running a generated script
-------------------------------------------

Before running a script created by an LLM, quickly verify:

- Does it import ``manimlib`` rather than ``manim``?
- Does it use ``ShowCreation`` rather than ``Create``?
- Does it use ``Tex`` instead of ``MathTex``?
- Does it use ``GREY`` rather than ``GRAY``?
- Does it avoid OS-specific fonts or absolute paths?
- If you only need part of the scene, would ``--preview-at``, ``--preview-range``, or ``-n start,end`` be faster?
