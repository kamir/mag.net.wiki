## (1) Mobile Data Acquisition

Currently, there is just one mobile app for Android (version 4.4 and higher). The web based user interface is as simple as the Media Wiki software - since a Media-Wiki is the backend of the MAG.net toolbox.

After loading the app, it is ready to take notes, if the green bar is visible in the bottom. If the server is not
available this bar is red and the app can not be used. Make sure, that your device is connected to the network.
[[https://raw.githubusercontent.com/kamir/mag.net/master/app/src/main/docu/v1/screen1.png|width=180px]]
![screen1](https://raw.githubusercontent.com/kamir/mag.net/master/app/src/main/docu/v1/screen1.png)

The initial context is selected via "Semantic-Context Settings". Here we can switch users and servers. I use the public and the private Wikis from one single device.
![screen1-1](https://raw.githubusercontent.com/kamir/mag.net/master/app/src/main/docu/v1/screen1-1.png)

Currently it is possible to select a user name, a project, which defines the context of your pixnode, and activity type and the server to store the data.
![screen2](https://raw.githubusercontent.com/kamir/mag.net/master/app/src/main/docu/v1/screen2.png)

Now it is time to take visual note. Take a photo and you are ready to go. If GPS is available and the POI 
checkbox is checked your note has also a geo-context, beside the project, user and temporal context.
 ![screen5](https://raw.githubusercontent.com/kamir/mag.net/master/app/src/main/docu/v1/screen5.png)

The "Arrow+Cloud" icon starts the image upload to the image processing service.
![screen3](https://raw.githubusercontent.com/kamir/mag.net/master/app/src/main/docu/v1/screen3.png)

In a second step you can create the pixnode in your wiki. Press the "Cloud (+)" button to start this procedure.
![screen4](https://raw.githubusercontent.com/kamir/mag.net/master/app/src/main/docu/v1/screen4.png)

A special pixnode can be created by pressing the folder button. In this case, you define a context page. All projects, which define individual contexts can have such a page. This type of pages lists all linked pixnodes automatically.
![screen6](https://raw.githubusercontent.com/kamir/mag.net/master/app/src/main/docu/v1/screen6.png)




## (2) Private Storage for Linked Facts
The storage component has two layers. First, we store the Pixnode on a pixnode-server, which is simply a place, where the image file and the annotations file can be stored.

The second layer is the Media-Wiki with Semantic Wiki extensions. Here we place the interlinked Pixnodes. 

The storage components are always under your control! All you need is a pixnode-server. Currently we run one, but because of crazy people, we closed the doors for the public audience. Sorry, but there is a better way of doing that. We offer a step by step guide to setup the Pixnode server, a parcel to deploy it on your Hadoop cluster and a Docker imager to run the self-contained Pixnode server in an autarchic way.

