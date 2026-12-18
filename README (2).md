# Crystal Maze – CSC317 Final Project

## Team
- Omar Osama Moghazi — 320240119
- Omar Emad Farouk — 320240001
- Amgad Deyaa — 320230177

## Overview
Crystal Maze is a real-time 3D maze exploration game. The player explores a procedurally generated labyrinth, collects 10 crystals, opens the gate, and reaches the exit.

## Technology
- Unity 6 (project version recorded as `6000.3.9f1`)
- C#
- Unity Input System
- Unity Physics (Rigidbody, CapsuleCollider, trigger colliders)
- Unity built-in Standard shader/material properties
- Unity NavMesh components in the enemy implementation

## Controls
- `W/A/S/D` or Arrow Keys: move
- `Space`: jump
- Hold Right Mouse Button and move mouse: orbit the camera
- `R`: restart/rebuild the maze

## Main Features
- Procedural maze generation
- Third-person follow camera with orbit and collision avoidance
- Crystal collection objective (10 crystals)
- Crystal rotation and vertical bob animation
- Directional lighting, ambient lighting, and material properties
- Gate unlock and exit trigger
- Timer and best-time tracking
- Enemy chase, damage, audio, and VFX systems are included in the project assets/scripts; verify their references in the selected gameplay scene before release.

## Open and Run
1. Extract the full Unity project folder.
2. Open Unity Hub.
3. Add/select the folder containing `Assets`, `Packages`, and `ProjectSettings`.
4. Open with Unity `6000.3.9f1` or a compatible Unity 6 version.
5. Wait for import and C# compilation to finish.
6. Open the intended gameplay scene. Confirm with the team whether the final entry scene is `SampleScene`, `TP2`, or `NeonArena`.
7. In **File → Build Profiles**, add the intended scene to the Scene List. The submitted archive currently has an empty `EditorBuildSettings` scene list.
8. Save the project and press Play to test.
9. To create a standalone build, select the target platform in Build Profiles, configure Player Settings, and click Build.
10. Test the generated build on the presentation computer before submission.

## Graphics Techniques to Explain
- Directional light with soft shadows and ambient lighting.
- Built-in Standard shader materials with different colors, metallic/glossiness values, and emission.
- Third-person camera follow, mouse orbit, smoothing, and sphere-cast collision handling.
- Animated crystals using rotation and a sine-wave bobbing motion.
- Rigidbody-based player movement, jumping, and collision handling.

## Known Submission Checks
- Add at least two actual image textures (for example, wall and floor) if texture mapping is required. The supplied archive did not show image texture files in the Assets tree.
- Confirm the enemy prefab is placed in the intended scene, has a valid NavMeshAgent, and has a player reference.
- Confirm audio clips and VFX prefabs are assigned and triggered in gameplay.
- Test the 10-crystal gate-unlock and exit-victory sequence.
- Capture screenshots showing the enemy chase, camera orbit, open gate, and victory state.
- Record a 2–5 minute demo video.
- Ensure all three members make meaningful Git commits and push the complete project to a public repository or grant instructor access.

## GitHub Setup
Create a public repository named `CrystalMaze-CSC317` (or another team-approved name). Add the complete Unity project, this README, and a `.gitignore` suitable for Unity. Each member should clone the repository, contribute actual changes, commit with their own Git identity, and push their work. Do not fabricate commit history.
