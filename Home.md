# OKD(-dev) deployment example with customized name and HTTPS

## Deployment

1. Choose a server image. This viewer does and needs absolutely nothing on the server-side, thus NGINX is a good pick:  
![](https://github.com/Neural-Systems-at-UIO/OpenSeadragon/blob/master/wiki/osd01.png)
2. On the "Information" page there is nothing to do, click "Next"
3. On the "Configuration" page there is plenty to do:  
![](https://github.com/Neural-Systems-at-UIO/OpenSeadragon/blob/master/wiki/osd02.png)
    * A project is created, ```viewer```. It's also possible to add applications to an existing project
    * A name has to be picked for the application, ```openseadragon```
    * The GitHub repository has to be provided, ```https://github.com/Neural-Systems-at-UIO/OpenSeadragon.git```
    * The custom hostname can be provided here, ```openseadragon.apps-dev.hbp.eu```. The part preceding ```.apps-dev.hbp.eu``` is configurable. If the hostname is left empty, one is generated as ```<applicationname>-<projectname>.apps-dev.hbp.eu``` (would be ```openseadragon-viewer.apps-dev.hbp.eu``` for this particular deployment)
4. On the "Binding" page we don't need to do anything for this viewer
5. On the "Results" page there is not much to do, one can jump to the pages where building and deployment can be tracked.

After these steps and the actual build+deployment, [http://openseadragon.apps-dev.hbp.eu](http://openseadragon.apps-dev.hbp.eu) will be alive.

## HTTPS

6. In order to make communication secure, one has to visit the Applications/Routes view:  
![](https://github.com/Neural-Systems-at-UIO/OpenSeadragon/blob/master/wiki/osd03.png)
7. Click on the name of the route to be secured, ```openseadragon```:  
![](https://github.com/Neural-Systems-at-UIO/OpenSeadragon/blob/master/wiki/osd04.png)
8. And "Edit" the route from the "Actions" menu:  
![](https://github.com/Neural-Systems-at-UIO/OpenSeadragon/blob/master/wiki/osd05.png)  
When the route is insecure, there is also an "Edit" link listed under "TLS Settings"
9. The minimal change required is marking the "Secure route" checkbox. A suggested change is to "Redirect" insecure traffic (requests coming via plain HTTP). The option appears only after the "Secure route" checkbox is selected:  
![](https://github.com/Neural-Systems-at-UIO/OpenSeadragon/blob/master/wiki/osd06.png)  
There is a "Save" button on the bottom of the page, not visible on the screenshot.

After these steps, [https://openseadragon.apps-dev.hbp.eu](https://openseadragon.apps-dev.hbp.eu) will be alive and [http://openseadragon.apps-dev.hbp.eu](http://openseadragon.apps-dev.hbp.eu) is also redirected to it. The change can be noticed in the "Routes" views too:  
![](https://github.com/Neural-Systems-at-UIO/OpenSeadragon/blob/master/wiki/osd07.png)  
![](https://github.com/Neural-Systems-at-UIO/OpenSeadragon/blob/master/wiki/osd08.png)  
The highlighted ```https``` parts were ```http``` in the earlier description screenshots.