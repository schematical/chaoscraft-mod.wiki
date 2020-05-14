# How to Create a training room

---

Before we begin creating our training room, you need to have a ChaosNet account. (Click **[here](http://chaosnet.ai/)** to sign up! It's free!)

A training room allows you to create a training environment with various fitness criteria and a host of other settings.

Now we're ready to get started!

1. Once you've logged into your account, this would be your main page:

   

   ![Main Page](images/MainPage.png)

   

   ![](images/TrainingRoomButton.png)

   Click on the "Training Rooms" Button (highlighted in the red box) on the left.
   
2. Now click on the "Create New" Button shown below:
   

   ![](images/CreateTrainingRoom.png)
   
3. Enter the name of your training room in the highlighted box:
   

   ![](images/TrainingRoomName.png)


4. Now let's select the version of the `ChaosNet` backend to use: We'll select `v0.3.16` as that's the most stable and recommended version to use (`dev` is for things that are currently in development, so it can be highly unstable).
   
   
   ![](images/TrainingRoomVersion.png)	

5. The highlight field below contains the name of the "Role" for our bots. We'll leave that as "Default" for now:

	![](images/TrainingRoomRole.png)
	
	What `Roles` allow us to do is to create specialized groups among our organisms, for example: Hiders and Seekers, Hunters Vs. Gatherers, etc.,
	
6. After hitting the save, it should take use to the "fitness rules" page. What a "fitness rule" is a condition that we can specify to evaluate the performance of our bots. Click the "New Rule" Button.
   

   ![](images/TrainingRoomNewRule.png)
   
7. Let's the enter the name of our fitness rule. Let's say we want our bots to learn to gather wood, so let's call our fitness rule "gatherwood"
   

   ![](images/TrainingRoomFitnessRuleName.png)
   
8. Now let's the "Score Effect" value. "Score Effect" determines how much points the bots would score every time they perform a desired action defined in our fitness. Here we set the value to "10", meaning each time a bot gather a block of wood it gets rewarded 10 points. ![](images/TrainingRoomFitnessScoreEffect.png)


9. Now let's add a "Life Effect", what "Life Effect" is a way to add additional seconds for our organism to live. Let's set this value to "5" which means for every block of wood that is harvested, they get an extra 5 seconds to live. (The default lifespan of the bots is "15" seconds)
   

   ![](images/TrainingRoomFitnessLifeEffect.png)
   
10. Let's take a look at "Max Occurrences". This let's us set how many times a bot can score of this fitness rule. Let's say we se this value to "5", which means that the bot can score a maximum of 5 times from gathering wood blocks, anymore than that they won't score any more points. **But** we'll set our value to to "-1" which means the bot can score points as much as it can without limit from this fitness rule.
    

    ![](images/TrainingRoomMaxOccurrences.png)

11. Finally, let's take a look the "Event Type". This dropdown let's us select the type of fitness rule we want to use. As you can see from the screenshot below, there are a number of them:

    ![](images/TrainingRoomEventTypes.png)
    
    
    Since we want our bots to gather wood, let's go with `BLOCK_MINED`:
    
    ![](images/TrainingRoomBlockMined.png)

12. Finally, let's set the "Attribute Value". "Attribute Value" specifies what target our fitness should have. In our case, it's "*minecraft:oak_log*". 
    

    ![](images/TrainingRoomFitnessAttributeValue.png)
    

    After we're done entering the attribute values, let's hit the "Save" button next to the "Attribute Value"field.
    

    ![](images/TrainingRoomFitnesSave.png)

    

And that's it! Our training room is now setup!

Click [here](How-to-setup-Minecraft-to-work-with-ChaosCraft) for instructions on how to setup Minecraft to work with ChaosCraft. 

---

