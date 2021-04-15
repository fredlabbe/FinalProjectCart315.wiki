# Welcome to the FinalProjectCart315 wiki! 

For this iteration, I chose to continue my first prototype, because I am a huge fan on FPS Medieval games and I think there are not enough of them. 

I have been writing a book since I was 11 years old, because back then I did not have the knowledge and the resources necessary to create a video game. Now that I am starting to understand the basics, I try to make games that are closely linked to my Medieval Fantasy World as much as I can. There is a chapter at the start of the book where the main characters fight or watch a Medieval Turney. This gave me the idea long ago to create a Turney/Gladiator style type of game which would have storylines in between the rounds of the tournament. It is quite an ambitious project, but I needed to start somewhere. For the first prototype, I wanted to check if playtesters would enjoy a Melee Fighting Medieval FPS game as much as I would enjoy it, but in general the response was that they mostly enjoy 3rd Person for Medieval games. However, they said that they would be interested in trying a game that is in FPS. 

That leads me to the second iteration. The first thing that I wanted to do and check its reception by playtesters was the FPS Controller. The second main thing you need in a fighting game once you have a character is an enemy. Therefore, the second iteration was going to be focused on having a basic enemy AI that chases the player, turns towards it, stops at a certain distance of it and attacks of some sort. That was going to be the focus for the second iteration. What did I want to check specifically with the playtesters? Hence, my design question for the second iteration was: **Is having an AI that follows the player, turns and chases it before attacking threatening for a player in First Person?** 

Therefore, I wanted to ask many questions linked with this and other aspects of the prototype with the goal in mind. 

## Questions for playtesters:  

1. What do you think of the enemy detection so it turns and faces you? 

2. What do you think of the speed of the enemy? 

3. What do you think of the distance at which the enemy stops in front of you for attacking? 

4. Right now, the enemy only attacks in the console with a Debug.Log("Enemy attacking"); How can you imagine the actual attack animations and mechanics to be? Is there a certain way you think I should implement that? 

5. Within a certain reasonnable range, what do you think should be added or implemented? 

6. Any more changes, suggestions or advice? 


## Design Journal 

 Saturday March 27th 2021: I replayed every prototype so I could get a feel for what I would like to pursue. I also checked my grades and was unhappy that I did not get a good mark on the first one. I wanted to make it better, to make it good. I decided to continue this one and have a good mark on the second iteration and final version of the game to surpass myself. I would like to go forward and try to set the foundations for the Medieval Turney/Gladiator game that I've been wanting to make in my own world for so long. 

Monday March 29 2021: I went on my hunt for good youtube tutorials and inspiration. Found many of them, but especially a RPG series by Brackeys that has many things that I would like to implement like enemy AI, different stats for different characters/weapons/armor etc. which is something that I want to have eventually for my game even if it's only after the class. 

Thrusday April 1st 2021: Found many more videos in the last few days, but settled on following Brackeys' series. I started to clear my code and Unity from what I had before and started implementing a basic enemy as a prism elongated vertically. Using a Nav Mesh Agent, it can calculate the path to follow with the player as a destination, but only if in a certain looking range. That's the first thing I implmented. 

Friday April 2nd 2021: Continued to work on the look radius and making the enemy move towards the player. Started to implement the fact that the enemy would stop at a certain range from the player. 

Sunday April 4th 2021: Finished making the enemy stop at a certain range of the player. Many bugs occured until now that have taken many hours.  

Monday April 5th 2021: Started the code to make the enemy and the player attack themselves once they are close enough, accordig to many parent and child classes that keep track of the characters stats, their amount of health, damage, armor, etc. It is quite complicated and I feel lost a bit.  

Tuesday April 6th 2021: Almost finished to make them attack, but it does not work quite well. Also, I can't upload my game on Github anymore, I have many errors since a couple of days that I wrote Joachim about and he answered at the start of the week, but I couldn't make it work. Even asked Sylvain for help. I'll see tomorrow during class what is the problem with Joachim and also try to solve my bugs.  

Wednesday April 7th 2021: I solved the Github issue and some bugs with Joachim at the end of class, but I couldn't make someone playtest my game because of that. I asked Joachim if I could do a playtest on my own with my family and friends and make it count as my Playtest Grade for this iteration and he says yes. This is what I will do tomorrow. 

Thrusday April 8th 2021: Playtested the game with people I know and notes the responses in a Google Doc. Also scheduled a meeting tomorrow with Joachim to solve some issues that would take me tens of hours to solve while he knows what they are right away. 

Friday April 9th 2021: Had the meeting with Joachim and solved the issues with not a lot of problems like I thought. Started working on the Colosseum. 

Saturday April 10th 2021: Spent many many hours on the colosseum in Blender today. 

Sunday April 11th 2021: Finished the touchups on the Colosseum, but after 6h of trying to make the UV mapping work for the export to Substance Painter, I gave up and said okay it will look trash but I accept it. Continued watching tutorials for enemy AI, started to look or make a mesh for the enemy and for the players' arms. After exporting the trash textures out of Substance Painter and importing them in unity with the mesh, I realized that the materials were even more disgusting inside of Unity than Substance Painter. I therefore gave up on the textures and created a material inside of Unity. I still playtested with 3 persons in my household to check what they thought of the overall feeling of the game with the weirdly textured Colosseum, but I received a lot of positive feedback. They said that it looked heavenly/a bit like the Kings Cross Station at the end of Harry Potter and the Deathly Hallows Part 2, where everything is white and perfect and seemed out of this world, but not quite yet in the afterlife, which was exactly what I was aiming for with my design and my little story/context for this game. This art playtest was a success, despite the issues with the materials and textures.

Monday April 12th 2021: After trying to animate a prefab in Unity for the enemy, I gave up and found the blender project for the enemy online, the same as the prefab. I then followed courses that I had in Cart361 my 3D class from last semester to import animations from Mixamo (which I tried to make it work inside Unity but it wouldn't), Weight Painted the mesh according to the animations, exported it the right way and managed to get them working inside Unity. However, the Animator and Animtation Controller were not working. Worked also on finishing the AI so it goes along with the mesh and the soon to be working animations. 

Tuesday April 13th 2021: Hydro-Quebec cut the electricity for the whole morning, so I could only start working on it at 11h AM. I worked for 18 hours with some breaks to eat and walk my dog before finishing at 5 AM, 3.5 hours before class. Thanks Hydro-Quebec (My father works there also but that did not prevent anything)! Made the animations work with some minor issues that are still to be checked tomorrow with Joachim. The biggest hassle was the Health bars. I would make them work, change the name of a random thing that has no link or interaction with the healthbars and either one or the other of them would stop working. Finally made them work at 4 AM, so I saved the project and pushed it on Github so I had a working save somewhere before continuing. I renamed the game scene from SampleScene to GameScene and it stopped working again so I gave up. I finished working on the different menus and added sound effects and music before going to sleep.  

Wednesday April 14th 2021: Demonstrated my game in front of the class and solved the issues quickly with Joachim. For some random reason, the healthbars started working again, so I left them like that and made a WebGL build straight away. Joachim suggested to apply the same Lighting settings to the menu as the GameScene for it not to be overriden because the lighting and colors were getting disgusting when played through the menus, but not in the GameScene itself. I followed his suggestion, but it did not change anything, so I uploaded it to Itch.io, and realized it was working there and not on Unity, so maybe it was just a rendering bug inside of the Unity editor. Updated the design journal and copy pasted my homemade Playtest responses in this wiki, which I had forgotten to do.  


## Playtest response 

With this playtest, I wanted to test the enemy AI that I have programmed and how it effected the players, if they felt threatened and if there were modifications that should be made to it. I did not program the animations or the actual attacks yet, so it was rudimentary but the goal of this prototype was to add an enemy that can detect the player and follow it. I wanted to see through the playtesters if they felt threatened bu the rudimentary enemy with a FPS Controller for the player. 

In general, the playtesters either thought that it was weird that the enemy starts facing away from the player in a combat game where the fighters are supposed to be facing each other, but at the same time, they said that if there is a reason for the enemy to be like that, for example when an enemy is facing somewhere else in a game and hears the player coming in the back before turning around and facing it to fight it. My intention is that the game takes place in a Colosseum with eventually a crowd, so that the enemy would scream towards them to hype them up at the start before turning when the player approaches. I don't know if I will have time to do it, but it is something that I would want to do. Either if I have time or not, I think it is still nice to show off the fact that the enemy detects the player coming. 

Essentially, the playtesters said that the enemy was slow, so I think I will put it a bit faster,  but it will depend on the animations and on the 3D model chosen. There are not a lot of good free 3D assets online, so it will depend, but usually a gladiator is not a light person, so I think it would make sense that it is slow or at least that it looks like it is not spending too much energy to sprint, but rather to stay ready and in position facing its own opponent. It was almost unanimous that the character is slow though, so I will amp up the speed a bit, or maybe if I have time will implement a running animation. 

For knowing if the enemy was stopping at the right distance from the player, most of the playtesters thought that it was a bit close, but I guess I will check when the 3D model will replace the cube. It will also depend on the attack animation, so that its weapon seems to hit the player as realistically as possible according to the animations and the distance. However, I will keep the fact in mind that the playtesters think the enemy is a bit close to the player when I will implement the animations. However, it proves that they feel threatened by the enemy, which is a good thing and is positive feedback to my design question. 

For the suggestions, most of them talked about implementing more weapons, more choices in guear, armor, etc. They also suggested to add more enemies, or different enemies at different points in the game. I really like the idea of having lions or other animals/creatures like what the Romans used to do in antiquity. Depending on the story of the game, which for now tends to be focused on only 1v1 in a dreamy, heavenly realm, but if I am to continue the video game towards what I have been wanting to create since a long time (the Medieval Turney Fighting game). 

To conclude the playtest, in general, the players did feel threatened by the enemy due to their reactions to the enemy detecting them and getting very close to them, which seems even more threatening in First Person, because it seems even more realistic and a threat to you as the player. In that case, I think that the AI is efficient in threatening the player the way it is right now, and I think it will be even more threatening when there will be an actual enemy 3D model and some animations implemented. I have some minor adjustements in some values to make like the enemy speed, the values for the detection, etc. Overall, it is a successful playtest session, even though it was not made online completely since I had members of my family test it live with me, which is even better for feedback. 

## Conclusion of Project  
I really enjoyed making this project. I think it lays good foundations for the Medieval Turney Fighting game that I have been wanting to create for so long. I also think that with the improvements I have made, it compensates for the bad grades I have received or the first iteration of this prototype, and I think I have managed to make it good. Yes, there are still some minor bugs like the Raycast for the player when it is close to the enemy and the fact that the enemy seems to be stuck in walk animation once it gets close enough to you, but these are minor bugs that will be fixed when I make the real Turney game. It will be interesting to improve the game even more and maybe one day, who knows, actually be able to release it with my own assets and models.