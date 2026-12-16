# TITAN WARFARE

Godot project: **MECH ARENA: TITAN WARFARE**.

## Play the web build

The game is published on GitHub Pages:

https://aditya-build150.github.io/Titan-warfare/

## Update the published game

1. Replace the source archive in the repository root:
   `iron-titan-conflict-a29044f1-daa1-4782-a88b-6303fb5aa254.zip`
2. Keep `project.godot` inside the ZIP.
3. Push the updated archive to the `main` branch.

The GitHub Actions workflow at `.github/workflows/build-web.yml` exports the project for Godot 4.5.2 Web and deploys it to GitHub Pages whenever that archive changes. You can also run the workflow manually from the Actions tab.

The game source is kept separate from the V12 Engine Explorer repository.
