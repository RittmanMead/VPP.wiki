#Overview

To Install the Visual Plugin Pack perform the following steps

* Download the [Latest Version](https://github.com/RittmanMead/Visual-Plugin-Pack-for-OBIEE/archive/master.zip)
* Deploy to Weblogic
* Modify common.js

##Deploying to Weblogic

Extract the downloaded zip file to a temporary directory. The will create a "Visual-Plugin-Pack-for-OBIEE" subdirectory. Within this directory you will find a "rmvpp" folder, copy this folder to the following location

###On Windows

    <FMW HOME>\instances\instance1\bifoundation\OracleBIPresentationServicesComponent\coreapplication_obips1\analyticsRes\

###On Linux
    
    <FMW HOME>/instances/instance1/bifoundation/OracleBIPresentationServicesComponent/coreapplication_obips1/analyticsRes/

Open up the Weblogic Server Administration Console and
"Click Lock and Edit"

![](https://cloud.githubusercontent.com/assets/4244838/7180797/e341f0b0-e43c-11e4-8e61-a07d58a0bbe7.png)

Navigate to Deployments.

![](https://cloud.githubusercontent.com/assets/4244838/7180872/88bcff76-e43d-11e4-9ea7-8f40a4cc0e0b.png)

Click "Install".

![](https://cloud.githubusercontent.com/assets/4244838/7180871/88a8d4b0-e43d-11e4-8c95-237ed38e2b51.png)

Select the rmvpp directory and click "Next".

![](https://cloud.githubusercontent.com/assets/4244838/7181007/c32d09fc-e43e-11e4-828c-4fdbca77d00f.png)

Select "Install this deployment as an application" and click "Next".

![](https://cloud.githubusercontent.com/assets/4244838/7181006/c32a50c2-e43e-11e4-8773-79c8f2c4cf18.png)

Select "bi_server1" and click "Next".

![](https://cloud.githubusercontent.com/assets/4244838/7181004/c31ba130-e43e-11e4-838b-c9a6085f5731.png)

Select "I will make the deployment accessible from the following location" and click "Next".

![](https://cloud.githubusercontent.com/assets/4244838/7181002/c31b4e4c-e43e-11e4-9f1f-bfd51c78797e.png)

Select "No, I will review the configuration later." and click "Finish".

![](https://cloud.githubusercontent.com/assets/4244838/7181005/c31d53fe-e43e-11e4-897f-b37631ccd5ff.png)

Click "Activate Changes".

![](https://cloud.githubusercontent.com/assets/4244838/7181003/c31b6b84-e43e-11e4-8449-9049f4d16250.png)

Locate and select the "rmvpp" application from the deployment list. Click "Start" and then "Servicing all requests"

![](https://cloud.githubusercontent.com/assets/4244838/7181000/c3189364-e43e-11e4-9555-74e4f2d88ca0.png)

The application should now be ready.

![](https://cloud.githubusercontent.com/assets/4244838/7181192/7d317990-e440-11e4-8195-7671b6dc2806.png)

##Modifying common.js

In order for the Visual Plugin Pack to be loaded on every page within OBIEE, common.js needs to be modified.

The following single line of code needs to be added to the start of common.js.

    var src = document.createElement('script');src.setAttribute("type", "text/JavaScript");src.setAttribute("src", "/rmvpp/rmvpp.js");parent.document.getElementsByTagName("head")[0].appendChild(src);

common.js must be modified in the following 2 locations.

###On Windows

    <FMW HOME>\user_projects\domains\bifoundation_domain\servers\bi_server1\tmp\_WL_user\analytics_11.1.1\7dezjl\war\res\b_mozilla\common.js
    <FMW HOME>\Oracle_BI1\bifoundation\web\appv2\res\b_mozilla\common.js  

###On Linux

    <FMW HOME>/user_projects/domains/bifoundation_domain/servers/bi_server1/tmp/_WL_user/analytics_11.1.1/7dezjl/war/res/b_mozilla/common.js
    <FMW HOME>/Oracle_BI1/bifoundation/web/appv2/res/b_mozilla/common.js 


