
# Modern Package: Overwatch

[![image](https://user-images.githubusercontent.com/27934886/215299799-a018b1b0-9df9-4ee6-a3aa-e5d18f1b5f53.png)](https://www.paypal.com/donate?hosted_button_id=VJTQRPQ88WAS6)

> Tool by: [pimpindacrib](https://twitter.com/pimpindacrib)
> Package & Animations by: [Jay](https://twitter.com/JAYovr)
> Design by: [Tagni](https://twitter.com/_tagni)
> Writeup by: [Jay](https://twitter.com/JAYovr) & [MooshuBeef](https://twitter.com/MooshuBeef)


# Package Link
Download Here: [Community Modern Package v2.24](https://github.com/BroadcastGG/OW_Community_Modern/releases/tag/v2.24)

# First Installation

## Install the latest version of OBS Studio

- Make sure you have the [latest version of OBS Studio installed](https://obsproject.com/) 
- Close out OBS Studio for the next step (it will be launched automatically)

## Install the latest BGG Modern Package

Once you've downloaded the latest release, run the `.exe`. 

>When running the program you will likely get a windows warning saying "Windows protected your PC". Click on <kbd>More info</kbd> double check the .exe name as the one matching the Github file. Once verified, then click <kbd>Run anyway</kbd>.

![2021 01 18_installer](https://user-images.githubusercontent.com/27934886/221328832-3f3ebc1d-749c-4d89-8214-0e84fcf66fcb.png)


- The above window should launch. Select the destination folder where you want broadcast related files stored. The location or drive shouldn't matter.
- Click <kbd>Install</kbd>!

After the installation is complete, OBS Studio, the BGG Local Server (preview below), and the Scoreboard.exe should launch.


In order to make the new overlay compatible with OBS v24 and up, a local webserver  needs to be run in order for formatting to work correctly in OBS. **Absolutely no information is collected or sent with this**.

![2020 12 12_modern_launcher_web_server](https://user-images.githubusercontent.com/27934886/221328876-70e193aa-d85d-472b-87ee-e9592f23dfcb.png)


# Reopening After Installed
To relaunch everything after already installed, make sure OBS Studio, the webserver, and OW Scoreboard tool are closed. Then find the `launcher.bat` file in the installation directory and double click it. 

![2021 01 18_launcher_bat](https://user-images.githubusercontent.com/27934886/221328888-0782b4f0-47f3-47b4-9c6a-1cf3e2df0c96.png)

# Using the Tool
The `Overwatch Scoreboard Tool.exe` is the way to change your dynamic elements within the broadcast and its design. There are four tabs:
- **Match**: Team, team colors, player names, heroes, roles, maps, scores 
- **General**: Event name, talent, social media, match designation & naming, broadcast colors, assets
- **Replays**: List of replays & replay controls
- **Bracket**: Team listing, record, and bracket

## Match Tab
![broadcasttool](https://user-images.githubusercontent.com/27934886/221328898-4847c936-5771-44de-b439-6db5a4940f2d.png)

1. Put in your **Team Names** in the corresponding spots for Team 1 and Team 2. Note that if you need to swap sides during the match, simply click the <kbd>Swap</kbd> button and then click <kbd>Update</kbd>
2. If you have player information, enter their **names**, select the **hero**, and **role** under the corresponding team. Once you're done, click the <kbd>Update</kbd> button.
3. Enter in the **maps or map type placeholders** (Control, Hybrid, Assault, or Escort). The tool and package are able to handle up to 7 maps and will only show as many spots as are NOT blank. For example in the above image, only 5 maps will be shown (see map scene below)

## General Tab
![broadcast_tool_tab_general](https://user-images.githubusercontent.com/27934886/221328918-f5258588-3355-4810-b557-6efb59520846.png)

- `Message`: Enter the **name of your event**
- `Host`, `Caster1`, `Caster 2`: enter your **talent names** under each corresponding text box. For the Modern Package currently only the Host, Caster1, and Caster2 are utilized in scenes
- `Utility1` - `Utility4`: Show the **match schedule** for the day on the **Away** scene which contains the bracket

### Match References (Utility 1-4)
**Winners Bracket:**
> - Round 1: `r1m1`, `r1m2`, `r1m3`, `r1m4`, `r1m5`, `r1m6`, `r1m7`, `r1m8`
> - Quarterfinals: `qfm1`, `qfm2`, `qfm3`, `qfm4`
> - Semifinals: `sfm1`, `sfm2`
> - Winner Finals: `wfm1`
> - Third Place: `tpm1`
> - Grand Finals `gf1m1`, `gf2m1`

**Losers Bracket:**
> - Losers Round 1: `lr1m1`, `lr1m2`, `lr1m3`, `lr1m4`
> - Losers Round 2: `lr2m1`, `lr2m2`, `lr2m3`, `lr2m4`
> - Losers Round 3: `lr3m1`, `lr3m2`
> - Losers Round 4: `lr4m1`, `lr4m2`
> - Losers Semifinals: `lsfm1`
> - Losers Finals: `lfm1` 

*Note: Utility 5-8 are placeholders for a future scene such as the "next broadcast" or alternate schedule scene to be built in the future*


- `Utility 15` - `Utility-18`: Descriptions of the corresponding matches designated in `Utility 1` - `Utility 4` as below:

 <p align="center">
  <img align="center" src="https://user-images.githubusercontent.com/27934886/221328998-2dc22c88-abb6-461e-bda3-61203e8dffb0.png"> ➡ <img align="center" width ="640" height ="360" src="https://user-images.githubusercontent.com/27934886/221329029-ad7ce27e-e5bb-435f-8532-0657a6bb22ea.png"> 
</p>


- `Utility9` (Optional): If left blank, it will only show the current map (like below). Use this to indicate **how many maps/games are in the series** by writing **Bo1, Bo3, Bo5, Bo7**, and so on as in **best of x** maps.

 <p align="center">
  <img align="center" src="https://user-images.githubusercontent.com/27934886/221329892-2770ae3c-3d7d-4548-9929-d55daa9f802a.png">
</p>
<p align="center">
  <i> <b> Utility9 = Empty</b> </i>
</p>

<p align="center">   
  <img align="center" src="https://user-images.githubusercontent.com/27934886/221329915-3b501028-efc5-43a6-a7af-a460f8b9dafe.png">
</p>
<p align="center">   
  <i> <b> Utility9 = "Bo5"</b> </i>


**Images**: The scenes each image is used in
- `Image 1`:  lower left image on the **Break** Scene 
- `Image 2`: 
  - <b>InstantReplay</b> scene logo
  - Stinger transition main image when changing to the <b>In Game</b>, <b>InstantReplay</b>, <b>Map Pool</b>, <b>Team1</b>, <b>Team2</b>, <b>Bracket</b>, <b>Bracket Double</b>, <b>Replay w/Music</b>, <b>Away</b> scenes
- `Image 15`:
  - Lower right image on the **Break**
  - Stinger Logo when changing to desk scenes: `DuoCam Row`, `TrioCam Row`, `Analyst Special`, `Duo SingleCam`
- `Image 16`: Lower right logo on the In-Game scene

  
## Bracket Tab
![broadcast_tool_tab_bracket](https://user-images.githubusercontent.com/27934886/221330739-adef14e8-5c73-4192-9ac3-abc6f0952f94.png)

1. Enter the names of the teams, up to 16
2. If you have team logos that you want shown on the bracket scenes, then click on the <kbd>...</kbd> next to the team name and select the logo. 

   **NOTE**: It's best to use .pngs with transparencies in the empty space around the logos

3. After the names and logos are entered, click <kbd>Update Teams</kbd>. This will allow you to pick the team names from the dropdown menu in the next step

   **NOTE**: For the current package, we have scenes built for a single elimination bracket from the quarterfinals onwards, or a double elimination bracket from the Winners and Losers Semifinals.

4. If you want to show the bracket scenes in the broadcast, you must put the teams in the correct bracket location. Otherwise, you can put the day's schedule starting from the top text box of `Round 1`like in the example 


### Color Themes
  
- **Primary**: Background color behind all text
- **Secondary**: Color of most text
- **Tertiary**: Color of accents, color of the score and behind "vs" in the non in-game scenes
- **Quaternary**: Background color behind scores for non in-game scenes
- **Quinary**: Text color for matchup labels in bracket scenes, and "Playoffs" text, Away Screen match labels, and social media font color
- **Senary**: Font color for the Message on the Away Screen and Bracket Scenes (Default it is `BROADCAST.GG COMMUNITY PACKAGE`) 
- **Septenary**: Primary background color during the stinger transitions
- **Octonary**: Secondary (trailing) background color during the stinger transitions

## Replays: OBS Settings
  The OW Scoreboard Tool works in tandem with OBS Studio's built in Replay Buffer feature. It allows you to create replays, write notes, and recall a specific replay to play on broadcast in two clicks. 
    
**OUTPUT TAB**
  - Check off the `Enable Replay Buffer` Checkbox
  - Set the recording path into the `Replay` folder where you installed the package. Note: the last part of the path should be `Replay`, do NOT put the path into the playlist folder
  - Set the maximum Replay Time. For Overwatch, 15 seconds tends to work well but this will depend on your style and the meta

![obs_replaysettings](https://user-images.githubusercontent.com/27934886/221330964-4a0b376a-19b2-48b9-be67-5ce3ab402bc8.png)
    <BR>

**HOTKEYS TAB**
- Set a hotkey for saving the replay buffer - the combination should be something that ideally doesn't trigger any actions in game
      
![obs_replaysettings_hotkey](https://user-images.githubusercontent.com/27934886/221330999-cd258e8d-3a15-4365-98dd-fbf05e3f744e.png)
    <BR>

**ADVANCED TAB**
- Set the `Filename Formatting` to be <kbd>Replay</kbd>
- Check the box for `Overwrite if file exists`
- Set the `Replay Buffer Filename Prefix` to be <kbd>Replay</kbd>
  
![obs_replaysettings_advanced](https://user-images.githubusercontent.com/27934886/221331039-47272fe3-5433-400e-87ee-26fdfd91f22b.png)
  <BR> 
 
    
**TURN ON THE REPLAY BUFFER**
    On the main OBS Studio screen on the lower right, click on `Start Replay Buffer`. When it is running, the button will say `Stop Replay Buffer` to indicate it is running!
    
![obs_replay_buffer](https://user-images.githubusercontent.com/27934886/221331047-e38a40a8-d44c-4438-a893-33290ad9bd69.png)
<BR> 

## Replays Tab
When you save a replay from the buffer, it should show up in the Replays Tab on the OW Scoreboard Tool. 
  
  - By default the latest replay done will be played when transitioning to the Replay scenes
  - To select a different replay, click on the replay in the tab, then click `Set Replay`. The Replay scenes will show the replay from the beginning of the clip, even if you're already on the scene. Try showing several replays in a row during a postgame as your casters are doing the breakdown or during an interview to keep things interesting
  - You can use the dropdowns, checkboxes, and text boxes so it's easier to remember which replay is which. You can also use the button `Copy Details` if you want to copy all the context to be sent to your casters or desk
  - Clicking on a replay and clicking `Save Replay` will overwrite the file named `Desk Replay.mp4` in the Replay folder. It's not referenced in any scenes for the package, but can be useful if you're building your own show and using the tool
        
![wiki_scoreboard_replay](https://user-images.githubusercontent.com/27934886/221331069-850814bf-5e41-4012-95b9-1ebc1424f72e.png)


  
# Scene Walkthrough

## Scene: In Game
  - Set the team names, team logos, score, and colors on the `Match` tab on the OW Scoreboard Tool
  - Set the lower right broadcast logo in the `General` tab for `Image16`
  
![bgg-modern-ingame](https://user-images.githubusercontent.com/27934886/221331090-3416628f-3c59-4dcf-9156-752ae0ad5f22.png)


  
## Scene: InstantReplay
- Set the logo on the replay bug on the `General` tab under `Image2`
- The replay shown will be the latest replay from the buffer saved OR the replay set on the `Replays` tab in the OW Scoreboard Tool by clicking `Set Replay`
  
![wiki_replay](https://user-images.githubusercontent.com/27934886/221331104-577d3c42-e00c-4c61-ac67-869c256727af.png)
  <br> 

## Scene: DuoCam Row, TrioCam Row, AnalystSpecial, and Duo SingleCam
  
  These are all caster and host scenes for the different talent arrangements you may have on your broadcast. 
  
- First, get the video feeds of your casters. 
  - [OBS Ninja](https://obs.ninja/) is a great solution for this: it allows you to create a room and for your casters to send their video. Each caster will have their own link to bring into OBS Studio as a web source. Otherwise, Skype also allows you to have each person on the call as an NDI source, though Skype can mess with your casters' audio if you don't uncheck the ability for Skype to take control of mic gain.
  - Go to the Scene list in OBS Studio and scroll to the bottom. You'll see `Host NDI Framing`, `Caster 1 Framing`, or `Caster 2 Framing`. Add your caster video feeds as sources and move the source to the bottom of the Souces list like below (the LemonKiwi source in this example is where the caster video source should be)
  - Scale and position the source so the framing is how you want it. Don't worry about any "excess" outside of the red box - it will be automatically cropped out
  
![obs_framing](https://user-images.githubusercontent.com/27934886/221331143-3f40a97c-1ad8-4bef-8201-d45bb7b70a68.png)

Here's another example: 

![obs_framing_2](https://user-images.githubusercontent.com/27934886/221331151-22bb7d8a-6ff5-4b9a-8d5b-7cf7692c9a91.png)

  
  Here's the final result for the `DuoCam Row` scene with the following typed into the `General` Tab: 

<p align="center">   
  <img align="center" src="https://user-images.githubusercontent.com/27934886/221331175-9aebd76e-c521-4c67-b25f-f15bbbc28067.png">
</p>
 
![duocam_row_example](https://user-images.githubusercontent.com/27934886/221331180-4ff3d4a0-6a85-4b2a-b529-03043d6dc318.png)


## Scene: Map Pool
  This scene is for showing the progress of the series through maps. It has the capability of showing who won which map, and showing up to 7 maps. 
  
  - Select the map order from the dropdown menus
  - Once a map is completed, enter the score and check off the `Completed?` box
  
  
![wiki_map_set_example](https://user-images.githubusercontent.com/27934886/221331349-f8fbb66b-9344-4716-962a-8f5552fd23a0.png)

<p align="center">   
  <img align="center" src="https://user-images.githubusercontent.com/27934886/221331365-4be79fd6-4233-45d2-afa8-b83683074075.png">
</p>
  
  
## Scene: Team1 & Team2
  Show team rosters including main hero and role. 
  - Set the team logo, name, player names, and role on the `Match` tab
  - Set the lower left and right logos in the `General` tab under `Image1` and `Image15` respectively

![wiki_team1_example](https://user-images.githubusercontent.com/27934886/221331408-da645acd-1913-421f-9571-73d0a8bd9cb9.png)

<p align="center">   
  <img align="center" src="https://user-images.githubusercontent.com/27934886/221331420-b97aaa3f-db93-4d05-b42a-0377a7235cd0.png">
</p>

  
## Scene: Bracket & Bracket Double
  These two scenes are for use in a playoffs bracket: Bracket is a single elimination from the Quarterfinals onwards, or a Double Elimination Bracket from the Semifinals onwards.
  
### SINGLE ELIMINATION BRACKET
Here's an example of how the single elimination bracket can look like: 

**NOTE:** make sure to click "Update Teams" BEFORE you can select the team from the dropdown menus to the right

![wiki_bracket_example](https://user-images.githubusercontent.com/27934886/221331468-ffffb3e5-2e73-4218-bfa5-1ac242ab315c.png)


Here's the corresponding input for the tool on the `Bracket` tab 

![wiki_bracket_example_tool_input](https://user-images.githubusercontent.com/27934886/221331482-4e5508d4-54e5-4caf-9c0f-63a7969fbcd3.png)
  
### DOUBLE ELIMINATION BRACKET
And for the double elimination bracket example:
  
![wiki_bracket_double_example](https://user-images.githubusercontent.com/27934886/221331502-26ee68df-37e8-4c23-98dc-7929704e0415.png)

  And the corresponding input for the tool on the `Bracket` tab. There's some scrolling involved... 

![wiki_bracket_double_tool1](https://user-images.githubusercontent.com/27934886/221331517-8dd7b215-32b9-466f-aed0-5da22a92e104.png)


Note the scroll bars to navigate to Loser's Semifinals and Finals 

![wiki_bracket_double_tool2](https://user-images.githubusercontent.com/27934886/221331551-90647b9b-7d77-49f8-83b5-1a2c39fb3a1b.png)
  
## Scene: Away 
- Set the teams and matchups between the `General` and `Bracket` Tab. See the instructions starting with the General tab above for how to set up these sections
- Set the text at the very top in the `General` tab under `Message` 
- Set the social media tags in the `General` tab under `Utility10` 
- **The default code is as follows**:
  `<div><span class="twitch">Broadcast<span class="gg"><b>GG</b></span></span></div><div><span class="twitter">Broadcast<b>Dot<span class="gg">GG</span></b></span></div>`
  
- **Other notes**:
    - `<span class=”twitch”>*</span>` - Adds Twitch logo to the beginning of the span
    - `<span class=”twitter”>*</span>` - Adds Twitter logo to the beginnning of the span
    - `<span class=”gg”>*</span>` - Changes the text inside this span to Color 3
    - `<b>*</b>` - Changes the text inside bold


- Set the lower left and right logos in the `General` tab under `Image1` and `Image15` respectively
  
![wiki_starting_soon_with_teams](https://user-images.githubusercontent.com/27934886/221331695-05a35fc4-bf73-4b01-8414-a43abb192397.png)
  
  
  Here's an example: 
  
![wiki_away_example](https://user-images.githubusercontent.com/27934886/221331851-510a457c-9c41-477d-b816-b54222b7d03b.png)


The inputs on the `General` tab

<p align="center">   
  <img align="center" src="https://user-images.githubusercontent.com/27934886/221331738-70d9f7f1-14c1-4d13-8808-54a42994ff99.png">
</p>


And the inputs on the `Bracket` tab

<p align="center">   
  <img align="center" src="https://user-images.githubusercontent.com/27934886/221331742-e2e4ac6e-c6be-4d70-bd99-8d3aa26c9106.png">
</p>

  
**NOTE:** If you want the `Away` scene to point to different matchups, you need to change `Utility1-4` so it looks at the correct bracket matchup. See the chart in the Using the Tool > General Tab section above. Since Utility1-4 points towards the round 1 matches 1-4 (r1m1, r1m2, etc), the tool looks at the Round 1 matches in the `Bracket` tab. 




# FAQ 

## How do I remove an image from the broadcast?
  
  1. Find the corresponding place in the broadcast tool window where the image is set
  1. Right click the <kbd>...</kbd> 
  1. Click `Reset Image`
  1. Click the `Update` button for that particular tab

## Have any other questions? 
  Come through to the `#bgg-tools` channel in our [Discord](https://www.discord.gg/broadcastgg)  
  
  # Support The Project!
This project is completely free and open source. Contributing helps offset costs of web hosting and annual taxes (which is being paid for out of pocket right now). 
  
  **Want something in the tool? Contribute to a Feature Bounty!** 
  In contributing, you can identify a desired feature for the tool and package. For example, if you really want to see a Rocket League format, there will be a bounty for adding a new format where the person who contributes the Rocket League compatible package will get paid out. Add your request to the text of the donation and feel free to follow up with MooshuBeef#1337 [in the Discord](https://discord.gg/broadcastgg)

![supporttheproject](https://user-images.githubusercontent.com/27934886/221331884-40567f7b-0aae-49a8-ae3d-05c3f6ae800a.png)(https://www.paypal.com/donate?hosted_button_id=VJTQRPQ88WAS6)


[![image](https://user-images.githubusercontent.com/27934886/215299799-a018b1b0-9df9-4ee6-a3aa-e5d18f1b5f53.png)](https://www.paypal.com/donate?hosted_button_id=VJTQRPQ88WAS6)
