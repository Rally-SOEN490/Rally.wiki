This section present the UI mockups corresponding to user stories planned for each sprint. 
 
## Iteration 1 Mockups
**Note:** These mockups are not related to a specific user story yet. The main pages of each component from the navigation bar was created to give a general idea of what they should look like and what they should contain.

### Sign Up Page + Login Page + Reset Password Page 
**Description:** Allows users to create a new account to save personal preferences, log into an existing account to access their personal dashboard and reset passwords to recover their account. 

<img width="1031" height="729" alt="image" src="https://github.com/user-attachments/assets/b84b54d4-35d7-4b9d-85e7-59a01fcb7a77" />

**Personas:** Marc-Antoine (Organizer), Sophie (Team Captain), Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use this screen to create a personal account to save preferences, log into their account to view their saved preferences and reset their password to regain access to their personalized preferences. 

### Profile Page
**Description:** Allows logged in users to edit their profile by modifying their interests, position and team. The profile displays the awards received and past tournament results. 

<img width="671" height="704" alt="image" src="https://github.com/user-attachments/assets/953133a5-2705-4ad3-ad9f-6076bc2ec1d3" />

**Personas:** Marc-Antoine (Organizer), Sophie (Team Captain), Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use this screen to modify their interests, position and team they are currently playing on and to view their awards and past tournament history. 

### Settings Page
**Description:** Allows logged in users to modify the app settings according to their preferences and needs. These settings include language preference, notifications alerts and account login information. 

<img width="682" height="837" alt="image" src="https://github.com/user-attachments/assets/73a9f3fc-29f3-4cca-9ad0-a46bdbca7a89" />

**Personas:** Marc-Antoine (Organizer), Sophie (Team Captain), Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use this screen to personalize the app, including notification preferences, app preferences, account and login information and help and support, allowing users to control how the app behaves by default. 

### Search Pages
**Description:** Allows logged in users to search tournaments to participate in and players to invite based on their profile, by applying a variety of filters. 

<img width="1101" height="720" alt="image" src="https://github.com/user-attachments/assets/b65a048e-6a1f-41cd-bd51-9dd334e2bf88" />

**Personas:** Marc-Antoine (Organizer), Sophie (Team Captain), Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use this screen to register for specific tournaments and invite players to join their team. They can view tournament details in the tournament search page, and view player details in the player search page, by switching a toggle. 

### Home Page
**Description:** Allows logged in users to view upcoming matches, sponsored tournaments, recruiting teams and latest announcements. 

<img width="330" height="723" alt="image" src="https://github.com/user-attachments/assets/c609731a-713a-4bcc-98b7-e3d2e041a5bd" />

**Personas:** Marc-Antoine (Organizer), Sophie (Team Captain), Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would view this screen when they first open the application after signing/logging in. They can view a welcome message and latest announcements, as well as access tournaments or recruiting teams from this screen. 


## Iteration 2 Mockups
**Note:** This section presents the mockups for the user stories planned in Iteration 2: the authentication pages, which first appeared in Iteration 1 and now have comments explaining each element and some mockups of the Search page.

### RALLY-15: Sign Up

**Description:** Allows new users to create an account with their full name, e-mail and password. A confirmation e-mail is sent to verify the address.

<img width="428" height="662" alt="Screenshot 2026-11-04 at 7 52 29 PM" src="https://github.com/user-attachments/assets/10289daf-c137-4a5d-a173-ce7f715f921a" />

**Personas:** Marc-Antoine (Organizer), Sophie (Team Captain), Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use this screen to create a personal account, so their preferences, teams and tournaments are saved.

### RALLY-16: Sign In

**Description:** Allows existing users to log in with their e-mail and password. A "Forgot?" link leads to the reset password screen, and new users can go to Sign Up from the same screen.

<img width="386" height="654" alt="Screenshot 2026-11-04 at 7 53 23 PM" src="https://github.com/user-attachments/assets/bebfa4fc-b629-45ac-b58e-05e1dc942e4b" />

**Personas:** Marc-Antoine (Organizer), Sophie (Team Captain), Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use this screen to log in and access their saved preferences and personal dashboard.

### RALLY-18: Reset a forgotten password

**Description:** Allows users who can't access their account to enter their e-mail and receive a link to reset their password.

<img width="409" height="653" alt="Screenshot 2026-11-04 at 7 53 36 PM" src="https://github.com/user-attachments/assets/25a17695-81dd-4d40-aa83-55c60ac30238" />

**Personas:** Marc-Antoine (Organizer), Sophie (Team Captain), Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use this screen to regain access to their account and their saved preferences when they forget their password.

### RALLY-20: Delete my account

**Description:** Allows users to permanently delete their account from the Settings page. A confirmation dialog explains that the profile, teams and tournament history are removed, and asks for the e-mail and password before deleting. A message confirms the deletion.

<img width="847" height="599" alt="Screenshot 2026-11-04 at 7 54 07 PM" src="https://github.com/user-attachments/assets/35f68608-ca3d-4fe7-bb0c-1370a1c7680f" />

**Personas:** Marc-Antoine (Organizer), Sophie (Team Captain), Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use this screen if they no longer want to use the app and want their data removed.

### RALLY-21: Change email or password

**Description:** Allows users to change their e-mail address or password from the Settings page. Both forms ask for the current password first. A new e-mail only takes effect after the user clicks the verification link sent to it, and a new password takes effect right away.

<img width="818" height="579" alt="Screenshot 2026-11-04 at 7 54 45 PM" src="https://github.com/user-attachments/assets/7344c7d6-1a8c-45cb-9365-eeb16156273a" />
<img width="876" height="631" alt="Screenshot 2026-11-04 at 7 55 14 PM" src="https://github.com/user-attachments/assets/9da0e330-ea24-4ec5-800a-bd870d4cad19" />

**Personas:** Marc-Antoine (Organizer), Sophie (Team Captain), Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use these screens to keep their account secure and reachable.

### RALLY-23: Add interest labels to my profile

**Description:** Lets a player choose their interests from their profile. A sheet groups the options into play formats (such as Indoor 6s, Beach 2s), positions (such as Setter, Libero), clubs and other preferences (such as Co-ed, Tournaments, Open gym). The player can select any number of options in each group. The chosen interests are saved to the profile and help others find players who match them.

<img width="518" height="527" alt="Screenshot 2026-11-10 at 7 23 02 PM" src="https://github.com/user-attachments/assets/e7d85f5a-29d8-4f2b-a75f-b823cd88dcbf" />

**Personas:** Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use this screen to say which formats, positions and clubs they like, so teams and tournaments suit them. Sophie (Team Captain) would see these interests when looking for players for her team.

### RALLY-24: Link Facebook & Instagram

**Description:** Lets a player connect their Facebook and Instagram accounts to their profile. The two icons under the player's name are the entry point. An unconnected icon is faded and takes the player to Settings, where they add the link. Once a link is connected, tapping its icon opens that Facebook or Instagram profile.

<img width="470" height="676" alt="Screenshot 2026-11-10 at 8 03 54 PM" src="https://github.com/user-attachments/assets/af9f3094-6778-4c74-9ddb-bf53d1822337" />

**Personas:** Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use this to let others find and follow them outside the app. Sophie (Team Captain) and Marc-Antoine (Organizer) would tap the icons on a player's profile to learn more about them before inviting them.

### RALLY-25: Mark myself as looking for a team 

**Description:** Lets a player mark themselves as looking for a team with a switch on their profile. Turning it on shows a "Looking for a team" tag under the player's name, and captains see this badge on the profile. Turning it off removes the tag. The change is saved right away.

<img width="732" height="544" alt="Screenshot 2026-11-10 at 7 23 38 PM" src="https://github.com/user-attachments/assets/c8b198f6-5642-46b8-8257-81d75f2654ad" />

**Personas:** Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use this switch to let team captains know they are open to joining a team. Sophie (Team Captain) would see the tag to find players who want to join.

### RALLY-27: Add a profile bio or status message

**Description:** Lets a player write a short bio or status message that appears in a "Your thought" bubble above their profile picture. Tapping the bubble opens an editor to write or change it, and an empty bio shows the "Your thought" prompt. The profile picture shown beside it also appears on the You tab.

<img width="519" height="522" alt="Screenshot 2026-11-10 at 7 57 27 PM" src="https://github.com/user-attachments/assets/6e61dd5f-1143-4fa7-a3c9-022d5d25cc59" />

**Personas:** Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use this to introduce themselves and say what they are looking for. Sophie (Team Captain) and Marc-Antoine (Organizer) would read it on a player's profile to get a sense of who they are.


### RALLY-174: See profile badges on player profiles

**Description:** Shows the badges a player has chosen on their profile, so other players can see them. The Awards screen lists all of a player's earned and locked awards, each with its tier and a progress bar, and lets the player choose up to 4 earned awards to show on their profile.

<img width="508" height="512" alt="Screenshot 2026-11-10 at 7 24 48 PM" src="https://github.com/user-attachments/assets/0b41ea23-fc12-407b-b93c-180c5e1a8050" />

**Personas:** Sophie (Team Captain) and Marc-Antoine (Organizer) would look at a player's badges to judge their experience before inviting them to a team or tournament. Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use the Awards screen to track their progress and pick the badges they want others to see.


## Iteration 3 Mockups
**Note:** For RALLY-112 and RALLY-115, the filtering mockups were added to the Iteration 2 mockups. The cards, search and sort are described in Iteration 2 above. This section only shows what's new: filtering.

### RALLY-48: Create Tournaments

**Description:** The first step of the tournament creation flow (Setup). The organizer enters the tournament name, location, number of courts, start and end dates and times, registration open and close dates, and a description with the rules. A note says they can publish now and set up pools, playoffs and the schedule once teams have registered.

<img width="408" height="731" alt="Screenshot 2026-11-08 at 5 26 17 PM" src="https://github.com/user-attachments/assets/20a79cc9-0d8b-492c-a3b6-fd8c8e467548" />

**Personas:** Marc-Antoine (Organizer) would use this screen to set up a new tournament with its basic details and registration window.

### RALLY-49: Add divisions to my tournament

**Description:** The second step of the tournament creation flow (Divisions). The organizer adds one or more divisions to the tournament. Each division has its own name, format (such as 6v6), type (co-ed, men or women), level range, maximum number of teams and price per team.

<img width="373" height="486" alt="Screenshot 2026-11-08 at 5 26 35 PM" src="https://github.com/user-attachments/assets/2860dba1-dee9-4e65-92cf-09e4f2169db3" />

**Personas:** Marc-Antoine (Organizer) would use this screen to offer different divisions in one tournament, so teams of different levels and types can register for the one that fits them.

### RALLY-111: Search Page Toggle

**Description:** Allows users to switch the Search page between Tournaments and Players. The search bar placeholder and the results list change with the toggle, and text search filters the selected list by name.

<img width="760" height="551" alt="Screenshot 2026-11-04 at 7 56 40 PM" src="https://github.com/user-attachments/assets/74ea0c09-c04f-401a-a196-5fcf02857cd9" />

**Personas:** Marc-Antoine (Organizer), Sophie (Team Captain), Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use this screen to look for what they need, either tournaments to join or players to find, from one page.

### RALLY-112: Browse Tournaments (1/2)

**Description:** Shows tournaments as cards that can be searched and sorted. Each card shows the date, name, time, venue, tags (surface and team size, format and level), price per team and how many spots are left, with a Register button.

<img width="535" height="614" alt="Screenshot 2026-11-04 at 7 58 17 PM" src="https://github.com/user-attachments/assets/1a721e22-378e-46ec-a598-1601a7ebfa82" />

**Personas:** Sophie (Team Captain) and Marc-Antoine (Organizer) would use this screen to find and register for tournaments that fit their team. Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use it to find a tournament that suits their level.

### RALLY-112: Browse Tournaments (2/2)

**Description:** A filter sheet opens from the filter button. Tournaments can be filtered by date, format, level, surface and team size, venue, price per team and spots available. Applied filters show as removable chips with a Clear All link, and a badge on the filter button shows how many are active.

<img width="824" height="557" alt="Screenshot 2026-11-04 at 7 59 55 PM" src="https://github.com/user-attachments/assets/0d30eb01-4545-4c69-bb9b-229e1f8d1f3c" />

**Personas:** Marc-Antoine (Organizer), Sophie (Team Captain), Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use the filters to narrow the list to tournaments that suit them.

### RALLY-115: Browse Players (1/2)

**Description:** Shows players as summary cards that can be searched. Each card shows the player's name, an overview of matches, wins and events, and an "Interested in" row of tags (such as level and position), with View profile and Message buttons.

<img width="538" height="626" alt="Screenshot 2026-11-04 at 7 57 29 PM" src="https://github.com/user-attachments/assets/a6f50785-a839-4e17-9655-3e93cbb234fa" />

**Personas:** Sophie (Team Captain) and Marc-Antoine (Organizer) would use this screen to find players to invite to their team. Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use it to find people to play with.

### RALLY-115: Browse Players (2/2)

**Description:** A filter sheet opens from the filter button. Players can be filtered by level, position and "Interested in", and the filters are applied with the Apply button.

<img width="451" height="537" alt="Screenshot 2026-11-04 at 8 00 07 PM" src="https://github.com/user-attachments/assets/6edfed2e-51f5-42fb-8404-ce40641b7954" />

**Personas:** Sophie (Team Captain) and Marc-Antoine (Organizer) would use the filters to find players who fit their team's needs. Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use them to find players at a similar level.

### RALLY-140: Apply to become an organizer

**Description:** This user story lets the user request organizer access from Settings, by describing the tournaments they run and sending the request for a Rally reviewer to answer.

<img width="872" height="581" alt="Screenshot 2026-11-12 at 10 44 05 PM" src="https://github.com/user-attachments/assets/3bbb10a9-7976-45cd-9a20-ee537ae75c85" />
<img width="563" height="573" alt="Screenshot 2026-11-12 at 10 44 17 PM" src="https://github.com/user-attachments/assets/1470f31e-9024-4e56-9b32-c4f7c947f5f6" />

**Personas:** Marc-Antoine (Organizer) would use this to get organizer access and start creating tournaments. Sophie (Team Captain) and Jordan (Aspiring Player) would use it if they also want to run their own events.

### RALLY-195: Settings Page

**Description:** This lets the user manage their account and the app's behaviour from one screen. It groups the user's e-mail and password, the notifications switch, app preferences (language, color theme, color blind mode, dark mode, large text mode and high contrast mode), help and support, and a request for an organiser account. Log out and Delete account sit at the bottom.

<img width="358" height="716" alt="Screenshot 2026-11-16 at 9 31 00 PM" src="https://github.com/user-attachments/assets/8695b7c0-eea6-444f-b321-b80e05334832" />

**Personas:** Marc-Antoine (Organizer), Sophie (Team Captain), Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use this screen to keep their account secure, choose which alerts they receive and set the language and look of the app. Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would also use it to request an organiser account if they want to run their own tournaments.

### RALLY-197: Navigation Bar

**Description:** This lets the user move between the main sections of the app from a bar at the bottom of every main screen. It has five tabs: Home, Events, Search, Notifications and You (the profile). The current tab is highlighted, and the highlight slides to the tab the user taps.

<img width="406" height="620" alt="Screenshot 2026-11-16 at 9 30 32 PM" src="https://github.com/user-attachments/assets/762095a1-ad39-423e-a9b1-49946ba9923f" />

**Personas:** Marc-Antoine (Organizer), Sophie (Team Captain), Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use this bar to move between finding tournaments and players, their own events, their notifications and their profile without getting lost.

### RALLY-53: See the registered teams & their players

**Description:** Shows the teams registered for a tournament, in order of registration, with the count out of the maximum (for example 10/15). Each team card shows its registration number, team name, number of players and the players' names, with an icon marking the team captain. Spots still open for registration are shown as empty spots.

<img width="228" height="631" alt="Screenshot 2026-11-08 at 5 33 59 PM" src="https://github.com/user-attachments/assets/7846e4b0-7b70-4365-9e98-0e11ae26e485" />

**Personas:** Marc-Antoine (Organizer) would use this screen to see who has signed up, check that teams are complete and know how many spots are left.

### Other mockups 
**Note:** These mockups were created during Iteration 3 and are not linked to a user story yet, because we are updating the user stories as we go. Comments and links to their user stories will be added in Iteration 4.

<img width="672" height="336" alt="Screenshot 2026-11-08 at 5 27 55 PM" src="https://github.com/user-attachments/assets/88ba9d10-b566-42b3-aeb7-e5a1b813a3d3" />


## Iteration 4/Release 1 Mockups

### RALLY-36: Create a team

**Description:** This lets the user sign up for a tournament by creating a team, choosing a division and a team name, and becoming its captain.

<img width="876" height="446" alt="Screenshot 2026-11-12 at 10 45 16 PM" src="https://github.com/user-attachments/assets/336d6fe8-0e06-4a48-91d9-cca050eee977" />
<img width="326" height="445" alt="Screenshot 2026-11-12 at 10 45 39 PM" src="https://github.com/user-attachments/assets/6f8f2a13-76b2-419b-9ad8-4d9f3fd7ccc1" />

**Personas:** Sophie (Team Captain) would use this to create her team and register it for a tournament. Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use it to start a team and sign up when they want to play in a tournament.

### RALLY-51: Publish my tournament

**Description:** A confirmation dialog the organizer sees before publishing the schedule. It warns that all registered players will be notified that the schedule is out, and that later changes send a "Schedule updated" notification. The organizer can cancel ("Not yet") or confirm ("Publish").

<img width="387" height="447" alt="Screenshot 2026-11-08 at 5 26 51 PM" src="https://github.com/user-attachments/assets/be90d83a-a942-47c6-8a01-1ebe09bb7194" />

**Personas:** Marc-Antoine (Organizer) would use this screen to confirm the schedule is ready before players are notified, so he avoids publishing by mistake.

### RALLY-68: See the tournaments I organize on my Events Page

**Description:** This is the Events page for an organizer account. It lists the tournaments the organizer manages as cards, each with the date, name, venue, format, a registered-teams bar (such as 10 / 15 teams) and a status tag (for example "Registration open" or "Full – schedule not published"). A "Create tournament" button starts the tournament creation flow, and a "My tournaments" section groups tournaments into Current, Upcoming and Past.

<img width="389" height="517" alt="Screenshot 2026-11-08 at 5 31 37 PM" src="https://github.com/user-attachments/assets/d8e8e047-75f1-47f4-8b4d-8068b71ee5fc" />

**Personas:** Marc-Antoine (Organizer) would use this screen to keep track of the tournaments he runs, see how many teams have registered, and open or create a tournament.

### RALLY-209: See my tournament’s overview page

**Description:** The overview page for one tournament, seen by its organizer. It shows the registration status, the tournament name, format, level and price, and how many teams have registered, with a button to view the registered teams. It also lists the tournament's details (location, date and time, registration dates and number of courts) and the description and rules players see. A Manage section shows the status of Pools, Playoffs and Schedule (Done or Draft) and opens each one. From this page the organizer can edit the tournament, publish the schedule, or cancel the tournament. Cancelling opens a confirmation dialog that explains all registered players will be notified, with an optional message to them.
**Note:** The cancel tournament dialog is a follow-up of this story and does not have its own user story yet.

<img width="385" height="707" alt="Screenshot 2026-11-08 at 5 32 31 PM" src="https://github.com/user-attachments/assets/aee5ac8a-306c-4e56-9df2-becaf9317f18" />
<img width="417" height="446" alt="Screenshot 2026-11-08 at 5 33 15 PM" src="https://github.com/user-attachments/assets/47427fa0-78e1-4801-bb01-68d3e33a2b76" />

**Personas:** Marc-Antoine (Organizer) would use this screen to manage a tournament in one place: check its details, see registrations, finish the setup steps, publish the schedule, or cancel it and let players know why.

### RALLY-225: See a tournament

**Description:** This lets the user see a tournament's details, such as the date, venue, price and how many teams have signed up, and sign up once sign-ups are open.

<img width="775" height="456" alt="Screenshot 2026-11-12 at 10 45 54 PM" src="https://github.com/user-attachments/assets/f6fd06c4-28ba-47b7-9cd6-e4bbfd244f2c" />

**Personas:** Sophie (Team Captain), Alex (Beginner Player), Maria (Casual Player), and Jordan (Aspiring Player) would use this page to check the details of a tournament and see whether they can still sign up. Marc-Antoine (Organizer) would see the page the way players see it.




