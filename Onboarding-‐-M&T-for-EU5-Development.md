Welcome to Modding MEIOU and Taxes for Europa Universalis V. The following is the teams technical on boarding guide! Below you find the steps to enable you to work within the mod team.

# 0) Our Organizational Structure

We are a team of many people and therefore need to protect our work with a proper process and access right structure. Currently there are three different access tiers, that are outlined below. Any new member starts as Contributor and can ask to be "upgraded" in Rank by the main M&T team. Requests for this should be send to the team lead or another senior member. Details on the team rules and setup can be found Discord [here](https://discord.com/channels/278953791586304005/1369447777603420220/1440305098679910521).

Our mods vision can be read [here](https://github.com/MEIOU-and-Taxes/MnT-EU5/wiki/MEIOU-and-Taxes-for-EU5-%E2%80%90-Mod-Vision).

Main area of communication is the teams development discord. All proposals and discussion should happen there.

Code is stored here in Github in this repository (or in personal forks). Work happens locally.

Design documents can be found in the teams document area in Google Drive [Link](https://discord.com/channels/278953791586304005/1369447777603420220/1452613223844024412). New design documents and proposals should be created there.

# 1) Our Development Process

Our development follows a Git Process with a mainline branch (develop) and work branches (feature, fix, balance) that are merged via reviewed pull requests to the mainline branch. Details are outlined here: [Development-Process](https://github.com/MEIOU-and-Taxes/MnT-EU5/wiki/Development-Process).

For Contributors: Before making changes please write a proposal in the [Design and ideas Forum](https://discord.com/channels/278953791586304005/1436354902875181198) in Discord and talk to or ping Team members for approval. Alternatively you can create a Github Issue.

Everything that is going on in Github is streamed into the dicord channel [github-tracker](https://discord.com/channels/278953791586304005/1435563275629629490).

# 2) Setting up your Development Environment

To work with the mod you need to follow the below steps to setup GIT properly.

0. (for Contributors) - Fork the "Mnt-EU5" Github repository via the [Code Overview](https://github.com/MEIOU-and-Taxes/MnT-EU5) to create your own working repository. 
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/17cf8fd7-43c6-4047-94f1-8a4eb27f2262" />

1. Install Git on your local PC in order to work with it. You can download it from [here](https://git-scm.com/install/). We recommend the following install options:
* Install Components = Git Bash, Shell Integratoin, Git LFS
* Editor = "VS Code",
* PATH Config = "Git from the command line and 3rd-party tools", 
* HTTPS transport backend = OpenSSL, 
* Line ending handling="Checkout as-is, commit as-is",
* Credential helper = Git Credential Manager

2. (Voluntary) Install a Git GUI Programm to make work easier. One recommendation is using [Fork](https://git-fork.com/).
3. Create a /mod folder in your EUV Documents folder like so C:\Users\**YOUR_USER_NAME**\Documents\Paradox Interactive\Europa Universalis V\mod
4. Use Git Command Line or GUI to clone the repository into the mod folder via HTTPS. Either the main repo URL or the URL of your fork if you are contributor. 
<img width="613" height="261" alt="image" src="https://github.com/user-attachments/assets/a6469a9d-c2d0-481d-9dd3-a766e9ed5e19" />

5. Create a Playset inside the EUV applications containing the mod.
6. Install a IDE to work with the code files. We recommend [Visual Studio Code](https://code.visualstudio.com/).
   1. If you use VSCode: Set Settings for file encoding to use UTF-8 with BOM as standard (Open VS Code, Hit Control + ',' and search for 'encoding') 
   2. If you use VSCode: Set settings for End of File (EOF) to use LF (Open VS Code, Hit Control + ',' and search for 'eol')
   3. (optional) Get some extension for PDX Code Highlighting and support like: [Paradox Highlight](https://marketplace.visualstudio.com/items?itemName=dragon-archer.paradox-highlight).
8. (optional) When working on the mod we recommend using the startup option "--debug_mode" in the steam application. This makes it so that the game shows debug information, console commands and that the game dynamically loads changes to most files.

Now you should be good to go to work on the mod! :)

# 3) Further Steps
If you need help modding or with the technical setup use the Discord channel [euv-modding-technicalities](https://discord.com/channels/278953791586304005/1437315577730568203).
If you need help with setting up git or your IDE use the Discord channel [help-with-git](https://discord.com/channels/278953791586304005/1435563275629629490).

First if you didnt already you should read the mods vision statement (link above). Additionally, we recommend reading the [Getting Started](https://eu5.paradoxwikis.com/Modding#Getting_started) area of the EUV Modding Wiki. The Wiki is a very important source of information.

Before working on the mod read up on what is happening in discord, engage in discussion, check the goal list in the design space (Link above) and the Changelog file. 

We use the naming scheme for Git commits as can be found here: https://www.conventionalcommits.org/en/v1.0.0/

For playing the mod you should either use develop (unstable) or one of the release branches in release/.

Last but not least: Dont be scared to make proposals! We are discusison enjoyers, lets talk about stuff in discord and if you need any help contact team members. If you feel like you would benefit from being "assigned" certain tasks insted of making up your own ideas, contact Beorsferth or some other Senior so we can make stuff happen.