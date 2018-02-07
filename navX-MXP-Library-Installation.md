# Setting up navX libraries with IntelliJ
## [Windows] 
#### Option 1
Click the download button from [here](https://www.pdocs.kauailabs.com/navx-mxp/software/roborio-libraries/java/).  After running the exe, IntelliJ should hopefully find it and manage all of the import settings.

#### Option 2
Download zip and run the setup, observe install path to make sure it matches with the steps below.
In IntelliJ do: 

File > Project Structure > Libraries > New Project Library (green plus) > From Java 

Then for path, it will be C:\Users\username\navx-mxp\java\lib\navx_frc.jar

## [Linux]
Go to [here](https://www.pdocs.kauailabs.com/navx-mxp/software/roborio-libraries/java/) and download the ***cross-platform library package***.
In that zip folder, there is a readme, follow the instructions carefully.
Afterwards, go to the [Windows] instructions and  follow Option 2 at "In IntelliJ do:" except the location of the jar file will be 

`~/navx-mxp/navx-mxp-libs/roborio/java/lib/navx_frc.jar`


## Eclipse
Follow instructions on the download page.


[naxX-MXP Library Download](https://www.pdocs.kauailabs.com/navx-mxp/software/roborio-libraries/java/)
