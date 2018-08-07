Answer to the following StackOverflow question:[Publishing an Angular 6 app with Asp.Net Core 2.1.1 on IIS](https://stackoverflow.com/questions/51635826/publishing-an-angular-6-app-with-asp-net-core-2-1-1-on-iis/51731516#51731516)

I was able to solve it by following the following steps:

1 - Create a new project in Visual Studio of the following type: **Visual C# > .NET Core> ASP.NET Core Web Application** click **OK**;
<a href="https://imgur.com/RtDXnDo"><img src="https://i.imgur.com/RtDXnDo.jpg" title="source: imgur.com" /></a>

2 - In the next window select model **Web Application (Model-View-Controller)**;
<a href="https://imgur.com/cCMmqSf"><img src="https://i.imgur.com/cCMmqSf.jpg" title="source: imgur.com" /></a>

3 - After creating the solution, delete the following highlighted files in print:
<a href="https://imgur.com/slvxQvy"><img src="https://i.imgur.com/slvxQvy.jpg" title="source: imgur.com" /></a>

4 - Access the directory of the .csproject file from the command prompt and create a new angular application, with the following command: **ng new "AngularApp"**;
<a href="https://imgur.com/MyA2oOi"><img src="https://i.imgur.com/MyA2oOi.jpg" title="source: imgur.com" /></a>
<a href="https://imgur.com/JvcNFnv"><img src="https://i.imgur.com/JvcNFnv.jpg" title="source: imgur.com" /></a>


5 - Access the file **HomeController.cs**, delete the other methods, leaving only the **Index ()** method;
<a href="https://imgur.com/4HwWBLx"><img src="https://i.imgur.com/4HwWBLx.jpg" title="source: imgur.com" /></a>
**strong text**
6. Move the **angular.json**, **package.json**, "tsconfig.json" and "tslint.json" files from the application directory ("AngularApp") to the root of the project directory:

7 - Delete the directory contents (highlighted in the print) of the angular application ("AngularApp"), keeping only the directories / files: **dist**, **node_modules** and **.gitignore**:
<a href="https://imgur.com/yTcvEZc"><img src="https://i.imgur.com/yTcvEZc.jpg" title="source: imgur.com" /></a>

8 - Move the **node_modules** directory from the application directory (**AngularApp**) to the root of the project directory (hint: execute this step outside of visual studio and with the solution closed);
<a href="https://imgur.com/o7Hj9AP"><img src="https://i.imgur.com/o7Hj9AP.jpg" title="source: imgur.com" /></a>

9 - Move all the contents of the directory **AngularApp/src** to the root of the directory of the angular app **AngularApp** and delete the directory **AngularApp/src**;
<a href="https://imgur.com/p5Im4Bp"><img src="https://i.imgur.com/p5Im4Bp.jpg" title="source: imgur.com" /></a>

10 - Edit the file **angular.json** editing the underlined lines in red, replacing **"sourceRoot": "src"** by **"sourceRoot": "AngularApp"**. And the content of **"outputPath"** by **"outputPath": "wwwroot/AngularApp/dist"**;
<a href="https://imgur.com/82FZrGS"><img src="https://i.imgur.com/82FZrGS.jpg" title="source: imgur.com" /></a>

11 - Still in file **angular.json** replace all occurrences of the term **"src"** with **"AngularApp"**;
<a href="https://imgur.com/GmK6OPT"><img src="https://i.imgur.com/GmK6OPT.jpg" title="source: imgur.com" /></a>

12 - Edit the file **tsconfig.json** by editing the underlined lines in red, including the following sequences:
**"include": ["./AngularApp", "./wwwroot/ts"]**

and **"compilerOptions." "baseUrl": "./wwwroot/AngularApp"**
    **"compilerOptions". "outDir": "./wwwroot/AngularApp/dist/out-tsc"**
According to the following print:
<a href="https://imgur.com/Sq4Vucl"><img src="https://i.imgur.com/Sq4Vucl.jpg" title="source: imgur.com" /></a>

13 - Delete the files **About.cshtml**, **Contact.cshtml** and **Privacy.cshtml** of the directory **"... /Views/Home"**.
<a href="https://imgur.com/BUVAP5H"><img src="https://i.imgur.com/BUVAP5H.jpg" title="source: imgur.com" /></a>

14 - Access the project properties (.csproj) and the **"Debug"** tab, add the application name at the end of the app address:
<a href="https://imgur.com/IAa10bg"><img src="https://i.imgur.com/IAa10bg.jpg" title="source: imgur.com" /></a>

15 - Access the command line directory ("AngularApp") and run the following command **ng build --watch**
<a href="https://imgur.com/FzkXqRm"><img src="https://i.imgur.com/FzkXqRm.jpg" title="source: imgur.com" /></a>

16 - Publish to IIS (7.5), access the application address and the following page will be displayed. Process concluded.
<a href="https://imgur.com/fet1xe3"><img src="https://i.imgur.com/fet1xe3.jpg" title="source: imgur.com" /></a>

Any questions, please post below on the questions, it will be my pleasure to assist you.

https://stackoverflow.com/questions/51635826/publishing-an-angular-6-app-with-asp-net-core-2-1-1-on-iis/51709729#51709729