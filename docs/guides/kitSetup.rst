Setting Up the Modding Kit
==========================

.. contents:: Contents
    :depth: 3

These are the requirements for making custom items with Unreal Engine and the Modding Kit.

Visual Studio
-------------

Download `Visual Studio <https://visualstudio.microsoft.com/downloads/>`_ 2019 or higher.

When running the installer, on the "Workloads" page make sure you select "Desktop & Mobile > 
Desktop development with C++" and "Gaming > Game development with C++".

If Visual Studio is already installed you can run the installer and press modify to add the
necessary workloads.

Unreal Engine 4
---------------

Open Epic Games launcher and go to "Unreal Engine" tab. 

Next go to Library and add a new engine version. 

Select 4.27.2 and press install.

Modding Kit
-----------

To develop your mods, you will need to use the AstroTechies ModdingKit, which can be downloaded from 
`this link <https://github.com/AstroTechies/ModdingKit>`_.

Choose "Code" -> "Download ZIP" on the GitHub website and unzip the file to wherever on disk you would like your project to be located.

If you are familiar with version control software, you may wish to instead clone the ModdingKit for easier updates.

Wwise (optional)
----------------
This step is not required.

Astroneer uses Wwise as its sound engine. If you want to make mods which play sounds, you may wish to install Wwise.

Go to the `AudioKinetic <https://www.audiokinetic.com/en/download>`_ website and click "Download Audiokinetic Launcher". Create an account if needed. After the launcher has finished downloading, open the installer.

Once the launcher is installed, open it and select "Unreal Engine" in the bar on the left side. If the "Astro" project is not visible, click on "Open other" and navigate to your ModdingKit's Astro.uproject file. Click on "Integrate Wwise in Project..." next to Astro.

Click on "Latest" and select ``All`` > ``2021.1`` > ``2021.1.14.8108``.

If you do not already have the Wwise SDK, click "Install Wwise ..." under "Wwise SDK". Once presented with options select these:

* Packages

    * Authoring

    * SDK (C++)

* Deployment Platforms

  * Apple

      * macOS

  * Microsoft

      * Windows

      * Visual Studio 2019

      * Visual Studio 2022


Continue through the rest of the prompts to install the Wwise SDK. After it has finished installing, click "Add Wwise to Astro" to return to the previous screen.

Change "Unreal Engine version" to 4.27. Leave "Wwise Project" empty.

Now press the ``Integrate`` button.

Generating Visual Studio project files (optional)
--------------------------------------------------
This step is not required.

If you'd like to use Visual Studio to edit or build the AstroTechies ModdingKit, simply right-click on the ``Astro.uproject`` file and select "Generate Visual Studio project files". You can then open the new "Astro.sln" file in Visual Studio and build the project as desired.

If the option does not appear, you can try to instead execute the following command on the command line:

.. code-block:: 

    "UE_INSTALL_PATH\Engine\Binaries\DotNET\UnrealBuildTool.exe" -projectfiles -project="PATH_TO_PROJECT\Astro.uproject" -game -rocket -progress


Replace **UE_INSTALL_PATH** with your Unreal Engine installation folder, which is usually found at ``C:\Program Files\Epic Games\UE_4.27\``. Replace **PATH_TO_PROJECT** with the path to your copy of the AstroTechies ModdingKit.

Example:

.. code-block:: 

    "C:\Program Files\Epic Games\UE_4.27\Engine\Binaries\DotNET\UnrealBuildTool.exe" -projectfiles -project="C:\Users\username\Documents\Astro.uproject" -game -rocket -progress

First-time Launch
--------------------------------------------------
Now, open the ``Astro.uproject`` file included with the AstroTechies ModdingKit by double-clicking it. If you receive a pop-up asking if you would like to rebuild missing modules, press "Yes" and wait.

If double-clicking the ``Astro.uproject`` file fails to open the project, right-click on ``Astro.uproject``, select "Open with" -> "Choose another app", scroll down and click "Choose an app on your PC," and browse to and select the executable file at ``UE_INSTALL_PATH\Engine\Binaries\Win64\UE4Editor.exe``. Replace **UE_INSTALL_PATH** with your Unreal Engine installation folder, which is usually found at ``C:\Program Files\Epic Games\UE_4.27\``.

Developing Mods
---------------

You can now start with the :doc:`kitModding` guide.
