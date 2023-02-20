* Download **all the .zip** files of a ZenID or SDK version into **one folder** from [downloads page](https://downloads.zenid.cz/) (no other files in that folder are expected) 
* Open [verify_signature.ps1](https://raw.githubusercontent.com/ZenIDTeam/ZenidKeys/main/verify_signature.ps1) and save it with the .ps1 extension.
* Open Powershell and run `<path_to_the_unzipped_script>\verify_signature.ps1 -sf <path_to_the_downloaded_zip_files> [-cf <path_to_cosign>]`
* If you don't supply path to folder where cosign.exe can persist Cosign will be downloaded to a temp folder and will be deleted after the script completes.

**Example:** 

* Download all version-related .zip files 

<img width="1460" alt="image" src="https://user-images.githubusercontent.com/55926809/219650284-72630fb0-022f-4664-a426-f4042eb666ee.png">


* Place the .zip files in one folder that doesn't contain any other files

<img width="805" alt="image" src="https://user-images.githubusercontent.com/55926809/219646574-56e288d9-19ff-4c50-8ae9-281a559143c3.png">



* Download the Powershell script [verify_signature.zip](https://github.com/ZenIDTeam/ZenID/files/10766222/verify_signature.zip) and unzip it

<img width="808" alt="image" src="https://user-images.githubusercontent.com/55926809/219651182-0820cdc4-aa26-42fb-a4cc-72554f01f89b.png">


* Run the script in powershell...

<img width="860" alt="image" src="https://user-images.githubusercontent.com/55926809/219686636-30648cb5-5ba9-418f-8a0f-6e9a868c3e16.png">
