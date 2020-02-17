Up to version 0.1r1, this library isn't provided as a static or dynamic library. It's completely contained on its header files, and so, installation only consists of telling your compiler where the `LJL` folder is.

First of all, head to the Releases tab on the Github page, download the last release's RAR file, and extract it somewhere that's easy to access from anywhere.
## Visual Studio
### Option 1
1. Create an empty project
2. Go to Project -> (your project name) Properties
3. In General, click the C++ Language Standard drop-down list, and choose ISO C++17
4. Go to C/C++ -> General. In Additional Include Directories, add the path where you extracted the LJL folder.

This is the best option.
### Option 2
1. Create an empty project
2. Go to Project -> (your project name) Properties
3. In the General tab, click the C++ Language Standard drop-down list, and choose ISO C++17
4. In the solution explorer, right click on Header Files, then Add -> Existing Item.
5. Go to where you extracted the LJL folder, select all the headers, and click Add. All headers should now be visible under Header Files.

This option clutters your Solution Explorer though, its just better to use the first option.


