The first time you use the HDM router, you will need to do some set up to establish default parameters. Follow these instruction to ensure you set yourself up for success when using the router.

# Fusion360 Settings
You will need to establish the router bit parameters and post-processor information to convert your 3D model into a usable g-code that the router can read and act upon.

_Router Bit Settings:_

Depending on the type of material being cut and the router’s capability, the feeds and speeds of the cutting tool must be adjusted to account for this. These settings are for LAMINATED FIBERGLASS SHEETS WITH AN 1/8” FLAT ENDMILL. Using other materials or tool bits will require different settings (mostly found through trial and error, but online resources can help).

In the Fusion360 screen, click Design > Manufacture

This changes F360 from designing mode (where you make your models) to manufacture mode (where you establish your toolpaths and create g-code).

![image](https://github.com/usfsoar/wiki/assets/28930150/1f50f4ce-aacb-411b-8db5-f4709ef462c8)

Now, click on the tool library tab.

![image](https://github.com/usfsoar/wiki/assets/28930150/792fbe15-8a53-4817-a248-d1a340743cb3)

Navigate to the 1/8” flat endmill (you can enable filters as shown below to help you find this). Right-click and copy the tool.

![image](https://github.com/usfsoar/wiki/assets/28930150/018c78ae-3d7b-475e-b724-e72f5153feb1)
![image](https://github.com/usfsoar/wiki/assets/28930150/3dd7d330-4fd5-431c-b184-ce12c2978922)

Now navigate to the local library, and click the “Paste tool” button.

![image](https://github.com/usfsoar/wiki/assets/28930150/1ea8fc72-0481-4c28-9efe-6214cd657d39)

Now, right-click on the tool you just pasted and select “Edit tool”. You will now be taken to a dialogue box to edit the parameters of this tool. Enter the following data under the “Cutting data” tab under the default preset.

![image](https://github.com/usfsoar/wiki/assets/28930150/ecd9dd08-71fa-4950-a4c5-f49119cf287c)

Click “Accept” (blue button, bottom right) to confirm the options. You have now set up the tool bit data!

_Post-processor Settings:_

The post-processor is what converts the toolpaths and 3D models into a usable g-code that the router software can interpret and then act upon. The HDM router has its own post-processor built into F360 which we must copy into our local library.

In the Fusion360 screen, click Design > Manufacture
This changes F360 from designing mode (where you make your models) to manufacture mode (where you establish your toolpaths and create g-code).

![image](https://github.com/usfsoar/wiki/assets/28930150/070391ca-d5c8-4073-9b63-788d3b2b8e1f)

Now, click “NC Program”

![image](https://github.com/usfsoar/wiki/assets/28930150/7d9c8b2a-ed56-4a44-b125-d0b5d63e1166)

You’ll be taken to the following dialogue pop-up. To the right of “Post”, click on the folder icon.

![image](https://github.com/usfsoar/wiki/assets/28930150/f6550abd-d335-48a9-9f3e-5f9a1598c1b3)

In the post library, click “Fusion 360 library” and scroll to Carbide 3D (you can sort the vendor by alphabetical order). Select the Carbide 3D - Carbide 3D (Grbl) option, and copy the selection.

![image](https://github.com/usfsoar/wiki/assets/28930150/9a6e3926-406a-4e04-bf58-ffafc748940b)

Now, click on the “local” tab (above “Fusion 360 Library) and click on the “Paste” icon to paste the Carbide 3D post-processor to your local library.

![image](https://github.com/usfsoar/wiki/assets/28930150/14b5a6b2-d164-44bd-b25c-d91b7f3b5e47)

Now in the same tab, click the Carbide 3D post-processor and click “Select”. This should remain as your default post-processor for future projects.

![image](https://github.com/usfsoar/wiki/assets/28930150/ced9fd88-a3b1-43f3-bf20-633b152eb984)

You have now set up the Carbide 3D post-processor!