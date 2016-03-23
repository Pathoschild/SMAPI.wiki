##### STEP 0
DOWNLOAD THE API AND KNOW HOW TO USE VISUAL STUDIOS / C#. THIS TUTORIAL IS ONLY FOR VISUAL STUDIOS.

#### Table of Contents

* [Step 1](#step-1) Open VS and Create a new Class Library for Visual C#
* [Step 2](#step-2) Reference the API and Base Game (Along with XNA/xTile if needed)
* [Step 3](#step-3) Have your main class set to 'public' and inherit from 'Mod', and implement Entry() and Events
* [Step 4](#step-4) Creating a Manifest
* [Step 5](#step-5-optional) Cleanup **(OPTIONAL)**
* [Step 6](#step-6) Testing/Use

#### STEP 1

1. Open Visual Studios. Please don't ask for help with this.
2. Go to 'File' at the top-left, mouse over 'New', and click 'Project...'
3. In the left pane, ensure that you are under the "Visual C#" template
4. Select "Class Library" in the center pane.
5. Give it some kind of name in the "Name" field at the bottom. Give it a custom location if you desire.
6. If it asks about a solution, have it create a new solution and name it the same as the project. For the purposes of this tutorial, your solution will only have a single project (mod)
7. Click the "OK" button on the bottom-right

#### STEP 2

1. On the right, you should see a pane for "Solution Explorer"
  * If you **do not** have the solution explorer, go to "View > Solution Explorer" in the top.
2. Right click on "References" and click "Add Reference..."
3. On the left, select "Browse" and then click "Browse..." on the bottom. 
4. Browse to "StardewModdingAPI.exe" and click "Add"
  * **Note: The API must NOT be in a ZIP/RAR or any other archive!**
5. You should see the API added to the list of Recent refences with a check box. Ensure that it stays checked.
6. Click on "Browse..." again, and this time browse to "Stardew Valley.exe" and click "Add"
  * This is the **actual game**. It will be wherever you installed SDV to.
7. Click "OK" on the bottom.
8. To add any other needed references, repeat this process. You are on your own for finding the locations of references.

#### STEP 3

1. Add "using StardewModdingAPI;" to the VERY TOP of your Class1.cs file (Class1.cs is just the default name of the class file, yours may vary)
2. Set your class as 'public' and have it inherit from 'Mod'
  
  ***
      public class Class1 : Mod
      {
      }
  ***
  
3. Implement the base override method, Entry()
  
  ***
      public class Class1 : Mod
      {
          public override void Entry(params object[] objects)
          {
              
          }
      }
  ***
  
4. Do whatever you need in the Entry() method, such as log that your mod initialized or subscribe to an event.
  * I will not go over how to subscribe to events. All events can be found in StardewModdingAPI.Events.*
  
  ***
      public class Class1 : Mod
      {
          public override void Entry(params object[] objects)
          {
              StardewModdingAPI.Events.GameEvents.UpdateTick += GameEvents_UpdateTick;
              Log.Verbose("SomeMod by Zoryn => Initialized");
          }
  
          private void GameEvents_UpdateTick(object sender, EventArgs e)
          {
              //This stuff will happen every update (60 times a second without lag)
          }
      }
  ***
  
5. ??????????
6. Profit

#### STEP 4

1. Right click on your **project** in the "Solution Explorer"
2. Mouse over "Add" and click "New Item..."
3. Scroll to "Text File" and set the "Name" to "manifest.json"
  * You should see "Schema: http://json.schemastore.org/web-manifest" in the top
4. Copypasta this json blob into your manifest:
  * NOTE: This json blob MAY be out of date! The API will automatically try and keep manifests up to date if one is present with at least some data.
  
  ***
      {
        "Name": "",
        "Authour": "",
        "Version": {
          "MajorVersion": 0,
          "MinorVersion": 0,
          "PatchVersion": 0,
          "Build": ""
        },
        "Description": "",
        "UniqueID": "",
        "PerSaveConfigs": false,
        "EntryDll": ""
      }
  ***
  
5. Fill in the fields in the blob as needed. 
  * If you **completely** remove the line that says "UniqueID", the API will generate a random one for you when it loads your mod. It is advised to keep the same ID once you obtain/set one.
  * Fields like "Name" should be set equal to a string value, such as "Example Mod" ("Name": "Example Mod",)
  * The field "EntryDll" is **required** at this time, and it's value must be the name of your DLL **with** .dll
  
#### STEP 5 **(OPTIONAL)**
  
1. Right click on "manifest.json" in the "Solution Explorer" and click "Properties"
2. Set "Advanced > Copy to Output Directory" to "Copy if newer"
3. Expand "References" in the "Solution Explorer" and highlight each reference
4. Set "Misc > Copy Local" to "False"
5. Right click your **project** in the "Solution Explorer" and click "Clean" followed by "Build"

#### STEP 6

0. At the top of VS is a dropdown that will probably say "Debug" - for the purposes of proper use click it and set it to "Release"
1. Right click your **project** in the "Solution Explorer" and click on "Open Folder in File Explorer"
2. Go into the bin/<DEBUG OR RELEASE FOLDER DEPENDING ON SUB-STEP 0 OF STEP 6>/
3. Create a new folder with the same name as your mod (for cleanliness)
4. Copy **your mod's DLL** and **manifest.json** into the folder of sub-step 3
5. Copy the **actual folder** from sub-step 4 into %AppData%\StardewValley\Mods
6. Launch **StardewModdingAPI.exe** and hope things work!

That **should** be a basic tutorial on everything needed for creating a basic mod.