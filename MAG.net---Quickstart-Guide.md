## 1 : Core Concepts

### Introduction
The **Pixnode** app is not another file management tool - OK, to be honest, internally we deal with files too!
But as a user, you do not have to deal with files. Start now and learn the new concept! It is is great and simple. Pixnodes are like digital ideas.

An idea has to be caught. It has to be expressed somehow in a way which allows others to access it. The saying "an images says more than thousands words" was the inspiration for Pixnodes. A convenient way to initiate a visual communication process is possible - (a) if an image exist, and (b) if access to details is simple, even years later. 

The MAG.net app takes all kinds of notes as photos on your mobil phone or tablet. It stores the photo and contextual data in a graph database and creates and index from this data. 

### Pixnodes
A Pixnode is simply a digital representation of an idea. It can be stored in (one or many) files inside a folder, which is accessible via HTTP over the web. The Pixnode has an unique identifier and this makes it a member of the
Linked Data family. The Pixnode offers simple node-functions: (a) export as RDF graph, and (b) import and attach new metadata. A set of neighborhood functions allow shared and collaborative thinking. 

####How To manage the Lifecycle of a Pixnode

Simple automatic contextualization only requires a photo. The following button sequence is used for taking a contextualized note:

[[https://github.com/kamir/mag.net/blob/master/app/src/main/res/drawable/photo216.png|width=48px]]
[[https://github.com/kamir/mag.net/blob/master/app/src/main/res/drawable/upload127.png|width=48px]][[https://github.com/kamir/mag.net/blob/master/app/src/main/res/drawable/add189.png|width=48px]]

_Take it! Ship it! Link it! (TSL)_

You can control your ideas! Define a new Pixnode, which acts like a container or a folder (for those who like to think in traditional patterns).

[[https://github.com/kamir/mag.net/blob/master/app/src/main/res/drawable/folder250.png|width=48px]]
[[https://github.com/kamir/mag.net/blob/master/app/src/main/res/drawable/folder250a.png|width=48px]]

_Define Hubs, and provide visual hooks!_

Even if a project context does not jet exist - maybe it is not worth to define one jet - you can link any Pixnode
to any project. Currently we create only one link inside the app, but the Wiki user interface allows modifications. We work already on a new version with some more contextualization features.
  
[[https://github.com/kamir/mag.net/blob/master/app/src/main/res/drawable/documents16.png|width=48px]]

_Tag it!_
  
## 2 : Mobile Data Acquisition

Currently, there is just one mobile app for Android (version 4.4 and higher). The web based user interface is as simple as the Media Wiki software - since a Media-Wiki is the backend of the MAG.net toolbox.

After loading the app, it is ready to take notes, if the green bar is visible in the bottom. If the server is not
available this bar is red and the app can not be used. Make sure, that your device is connected to the network.

[[https://raw.githubusercontent.com/kamir/mag.net/master/app/src/main/docu/v1/screen1.png|width=240px]]

The initial context is selected via "Semantic-Context Settings". Here we can switch users and servers. I use the public and the private Wikis from one single device.

[[https://raw.githubusercontent.com/kamir/mag.net/master/app/src/main/docu/v1/screen1-1.png|width=240px]]

Currently it is possible to select a user name, a project, which defines the context of your pixnode, and activity type and the server to store the data.

[[https://raw.githubusercontent.com/kamir/mag.net/master/app/src/main/docu/v1/screen2.png|width=240px]]

Now it is time to take visual note. Take a photo and you are ready to go. If GPS is available and the POI 
checkbox is checked your note has also a geo-context, beside the project, user and temporal context.

[[https://raw.githubusercontent.com/kamir/mag.net/master/app/src/main/docu/v1/screen5.png|width=240px]]

The "Arrow+Cloud" icon starts the image upload to the image processing service.

[[https://raw.githubusercontent.com/kamir/mag.net/master/app/src/main/docu/v1/screen3.png|width=240px]]

In a second step you can create the pixnode in your wiki. Press the "Cloud (+)" button to start this procedure.

[[https://raw.githubusercontent.com/kamir/mag.net/master/app/src/main/docu/v1/screen4.png|width=240px]]

A special pixnode can be created by pressing the folder button. In this case, you define a context page. All projects, which define individual contexts can have such a page. This type of pages lists all linked pixnodes automatically.

[[https://raw.githubusercontent.com/kamir/mag.net/master/app/src/main/docu/v1/screen6.png|width=240px]]




## 3 : Private Storage for your Linked Facts
The storage component has two layers. First, we store the Pixnode on a pixnode-server, which is simply a place, where the image file and the annotations file can be stored.

The second layer is the Media-Wiki with Semantic Wiki extensions. Here we place the interlinked Pixnodes. 

The storage components are always under your control! All you need is a pixnode-server. Currently we run one, but because of crazy people, we closed the doors for the public audience. Sorry, but there is a better way of doing that. We offer a step by step guide to setup the Pixnode server, a parcel to deploy it on your Hadoop cluster and a Docker imager to run the self-contained Pixnode server in an autarchic way.