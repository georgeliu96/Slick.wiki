## Frontend Routes

* `Root`
    * `App`
        * `Sidebar`
        * (Main Component) 

The main component, defined by routes in `App`, will be rendered next to our `Sidebar`

* `/`
    * `SplashPage` 
* `/login`
    * `NewSessionForm`
* `/signup`
    * `NewUserForm` 
* `/feed`
    * `WorkspaceIndex` 
        * `WorkspaceIndexItem` (*possibly go in a new sidebar component*)
* `/workspace/:workspaceId` 
    * `ChannelIndex` 
        *`ChannelIndexItem`
* `/channel/:channelId` 
    * `ChannelMessagesIndex` 
        * `ChannelMessagesIndexItem`
    * `Message Form`
    * `UserShowModal` (*upon clicking on an user*) 