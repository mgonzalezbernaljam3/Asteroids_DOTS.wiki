## Naming Conventions

As a general rule we use Uppercase for the first letter of every word in filenames. We treat file names differently depending on the type of asset. Please see below on how to name files.

**GameObjects and Prefabs**

Convention: Capitalise every word with no spaces. Example: `MenuButton` or `CharacterController`

**C# Scripts**

Convention: no spaces between words

Example

```
GameManager.cs
```

**Animation Controllers**

Convention: Prefix of AC, capital for every word, separated by an underscore

Example

```
AC_Main_Character.controller
```

**Animation Clips**

Convention: Prefix of AN, capital for every word, separated by an underscore

Example

```
AN_Record_Player_Stop.anim
```

**Folder names**

Convention: Capital for every word, no spaces or underscores

Example

```
Resources
PostProcessing
```

**FBX files**

Conventions:

- Static meshes use the prefix `SM_`
- Skinned meshes use the prefix `SK_`
- Nested meshes use `SG_`
- Capital for every word, separated by an underscore
- In the case of multiple types of the same name an suffix number at the end should be added

Example

```
SM_Door
SG_House_0
SG_House_1
```

**Materials**

Convention: Prefix of M, capital for every word, separated by an underscore

In the case of multiple types of the same name a suffix number at the end should be added

Example

```
M_Door
M_Grass_0
M_Grass_1
```

**Textures**

Convention: Prefix of T, capital for every word, separated by an underscore

In the case of multiple types of the same name an suffix number at the end should be added

Example

```
T_Diffuse.png
T_Color_0.png
T_Color_1.png
```

**Sprite Textures**

Convention: Prefix of ST, capital for every word, separated by an underscore

In the case of multiple types of the same name an suffix number at the end should be added

Example

```
ST_Home_Background.png
ST_Menu_Icon.png
```

**Shaders**

Convention: Prefix of S, capital for every word, separated by an underscore

Example

```
S_Mask.shader
S_Grayscale.shader
```

## C# Coding Standards

Follow all .NET Framework Design Guidelines for both internal and external members. Highlights of these include:

- Do not use Hungarian notation
- Prefix `_` for private variables.
- Do use camelCasing for private variables
- Do use camelCasing for public variables
- Do use PascalCasing for parameters (Public)
- Do use PascalCasing for function, property, event, and class names
- Do prefix interfaces names with “I”
- Do not prefix enums, classes, or delegates with any letter

The reasons to extend the public rules (no Hungarian, no prefix for member variables, etc.) is to produce a consistent source code appearance. In addition a goal is to have clean readable source. Code legibility should be a primary goal.

This is based of the [Microsoft Internal Coding Guidelines](https://blogs.msdn.microsoft.com/brada/2005/01/26/internal-coding-guidelines/).

Please see below for an example of these coding guidelines would look as a Unity Script.

```C#
// Imports
using System.Collections;
using System.Collections.Generic;

using UnityEngine;

namespace Asteroids.Scripts.Generic
{
    public class CodingStandards : MonoBehaviour
    {
        public int bigNumber = 1000;

        // Private members
        float _smallNumber = 0.1f;

        private void PrivateMethod(string aVariable)
        {
            Debug.Log("private");
        }

        // Start is called before the first frame update
        void Start()
        {

        }

        // Update is called once per frame
        void Update()
        {

        }
    }
}
```

## C# Performance tips

- Avoid using foreach loops
- Reduce usage of vector math, try and do calculations manually if possible
- Use cached transforms (create a private variable like cachedTransform = transform)
- Use localPosition for changing an objects position
- Cache Time.deltaTime
- Opt for arrays instead of Lists
