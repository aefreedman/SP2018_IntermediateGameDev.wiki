# Do the following before the first day of class

1.  [Join the Slack](https://join.slack.com/t/intermediategamedev18/shared_invite/enQtMzAxOTkzOTQ0Mzc0LTVkNDA3YTU4YmJkZTFiNTU0OWM4N2Y5YjViYzBmYzI4NGJmZjE1MjNmZjM4OTZkOTEwNDQ3NjdmNWQwZWQzNjU)
  - Use your @nyu.edu email address to sign up
  - I will use this for class communications
  - [Download the desktop or mobile client](https://slack.com/downloads)

2. [Download Unity](https://store.unity.com/download?ref=personal)
  - You should be using version `2017.3`

3. [Create a JetBrains student account](https://www.jetbrains.com/student/)
  - Make sure to sign up using your @nyu.edu email

4. [Download JetBrains Rider](https://www.jetbrains.com/rider/)
  - You should be using version `2017.3`

5. [Download SourceTree](https://www.sourcetreeapp.com)
 - You will need to make an account
 - Connect your GitHub account after you install the app

6. Make a GitHub account
 - Star this repository

7. Make an [Itch.io](Itch.io) account


***


# RESOURCES
## Quick Info
- [Unity cheat sheet](http://radiatoryang.github.io/unity-cheat-sheet/) by Robert Yang and Ramsey Nasser
- [Catlike Coding](http://catlikecoding.com/unity/tutorials/)
- [P4Merge](https://www.perforce.com/downloads/visual-merge-tool)

## References
- [Unity Documentation](http://docs.unity3d.com/Manual/index.html)
- [MSDN C# Reference](https://msdn.microsoft.com/en-us/library/618ayhy6.aspx)
- [The Nature of Code](http://natureofcode.com/book/) - Uses [Processing](http://processing.org) and Java, but the code is simple enough to transcribe to C# easily. [Chapter 1 - Vectors](http://natureofcode.com/book/chapter-1-vectors/) is a very good introduction to vectors and linear algebra in a programming context.
- [Game Programming Patterns](http://gameprogrammingpatterns.com) - Most of the content in this book is too specific and beyond the scope of this class, but I add it here if you're curious.

## Community Answers
- [Unity Answers](http://answers.unity3d.com)
- [Stack Overflow](http://stackoverflow.com)

- class Slack https://nyuintermediatesp2017.slack.com

### GIT COLLABORATION PROCESS

1. Commit and push your work on [your branch]
2. Right-click on your remote in the left sidebar, select "Fetch"
3. Right-click on [REMOTE]/master, select "Merge [REMOTE]/master into [your branch]"
4. Merge Conflicts may appear! Click on the merge conflicts and resolve them... you usually need to pick between the version in [your branch] or the version on [remote/master].
5. Make sure the merge-commit is finished, and then push [your branch]
6. Create a new Pull Request on GitHub.com
7. Ask a group member to review your PR. NEVER APPROVE YOUR OWN PR!!!

<!--
### HOW TO EXPORT WEBGL, UPLOAD YOUR GAME TO ITCH.IO, AND TURN IN PROJECTS
0. install Unity, MAKE SURE YOU CHECKBOXED "WebGL Build Support" IN THE INSTALLER! [it looks like this image](https://static1.squarespace.com/static/54a80d12e4b03ccd2a07ba13/t/56ae9001be7b96d398624585/1454280730161/?format=750w)
1. in Unity, switch to WebGL build target, and click "Build" (if WebGL is not enabled, re-install Unity and make sure to also install the WebGL module during installation)
2. in Windows Explorer or OSX Finder, ZIP the entire folder that Unity produces..... on Windows, right-click on folder and select "Send To >> Compressed Folder"... on Mac OSX, right-click on folder and select "Compress Items"
3. on itch.io, create a new game; select "HTML" format; upload the ZIP file; change dimensions to 1000 x 800; click "Save" at bottom;
4. on itch.io, click "view page" or browse to your game's actual page; verify it works
5. ... then copy the "Secret Link" URL at the top and paste it into the wiki for homework (or, set your game to "Public")
-->