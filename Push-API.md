## Experimental SHARE Push API Access  


#### Note: The Experimental SHARE Push API is undergoing heavy development, will soon be unavailable. Check back here for more information as we approach public beta!

------

We are developing experimental Push API access for the SHARE Notification service. 

The Push API accepts documents in the same [metadata schema](https://github.com/CenterForOpenScience/SHARE/wiki/SHARE-schema) as our notification outputs. 

---

### Sending content to the PUSH API

For an example of this in action using python, see:  
https://github.com/erinspace/SHARE_push_demo

- Register an API key on the [share-dev site](ttps://share-dev.osf.io)
    + [Create an account](https://share-dev.osf.io/) and sign in
    + In the upper right hand corner, click the gear labeled "settings"
    + On the left hand menu, click "Configure API Keys"
    + Give your new key a name, and create a new API key by clicking "Create New Key"
- Prepare your content. Your content should be in json format, with 2 fields.  
```
{
    'source': 'your source name',
    'events': [ { Your Events Here } ]
}
```
  - source is the name that you'd like to appear as the source on the notification service. 
  - events is a list of individual events that you'd like to send to the notification service. 

#### Formatting the Events

- Each event should be in the same format as the [current metadata output](https://github.com/CenterForOpenScience/SHARE/wiki/SHARE-schema)

#### Sending you Events      
- POST your content to the SHARE push API - ```http://share-dev.osf.io/api/dev/share/``` along with your OSF API key as authorization.
  + Note: for the time being, the server verification is not 100% set up, so when making the API request you'll have to disable verification. 
  + If you're using the requests module in python like in this [example pusher](https://github.com/erinspace/SHARE_push_demo), you'll have to set verify=False for the push request
  + This will be fixed soon!  
- If your content was accepted, you'll receive a ```201 Response``` from the server! 
  + Right now, malformed events are rejected, and send a ```400 response```. 
  + The reason for rejection along with specific instructions on how to fix the submission are included along in the text of the server response.  
  + An example of how to see this helpful text with python is included in the [example pusher](https://github.com/erinspace/SHARE_push_demo)

#### See your pushed content in Notifications! 
- Check out the [share notification stream](https://share-dev.osf.io/api/v1/app/6qajn/) to see your pushed content