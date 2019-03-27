## Frontend Routes

* `Root`
    * `App`
        * `Sidebar`
        * (Main Component) 

The main component, defined by routes in `App`, will be rendered next to our `Sidebar`

* `/`
    * `SplashPage` 
* `/get_started` 
    * `CreateWorkspaceForm`
    * `JoinWorkspaceForm`
* `/login`
    * `NewSessionForm`
* `/signup`
    * `NewUserForm` 
* `/feed`
    * `WorkspaceIndex` 
        * `WorkspaceIndexItem` (*possibly go in the sidebar component*)
* `/workspace/:workspaceId` 
    * `ChannelIndex`
        * `ChannelIndexItem`
* `/messages/:channelId` 
    * `ChannelMessagesIndex` 
        * `ChannelMessagesIndexItem`
    * `Message Form`
    * `UserShowModal` (*upon clicking on an user*) 