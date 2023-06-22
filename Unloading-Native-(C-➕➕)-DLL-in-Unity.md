```c++
// // main.cpp
// build this to a DLL, using, e.g., cl /LD main.cpp
// put main.dll in the root directory of your Unity project

#define DLL_EXPORT extern "C" __declspec(dllexport)

int i;

DLL_EXPORT int foo() {
	return i++;
}
```

```c#
// // Cow.cs
// put this in the Assets folder and attach to, e.g., the camera object

using System;
using System.Collections;
using System.Collections.Generic;
using System.Runtime.InteropServices;
using UnityEngine;

public class Cow : MonoBehaviour {
    [DllImport("kernel32", SetLastError = true, CharSet = CharSet.Unicode)]
    static public extern IntPtr LoadLibrary(string lpFileName);

    [DllImport("kernel32")]
    static public extern IntPtr GetProcAddress(IntPtr hModule, string procedureName);

    [DllImport("kernel32", SetLastError = true)]
    [return: MarshalAs(UnmanagedType.Bool)]
    static public extern bool FreeLibrary(IntPtr hModule);

    IntPtr library;
    delegate int Foo();
    Foo foo;

    void Start() {
        library = LoadLibrary("main");
        foo = (Foo) Marshal.GetDelegateForFunctionPointer(GetProcAddress(library, "foo"), typeof(Foo));
    }

    void Update() {
        Debug.Log(foo());
    }

    void OnApplicationQuit() {
        FreeLibrary(library);
    }
}
```