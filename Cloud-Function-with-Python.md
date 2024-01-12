# Introduction  

This will be a straightforward guide on how to schedule Python script on GCP using Cloud Function.

![](https://miro.medium.com/v2/resize:fit:1400/1*M_hAvJZVNbKTy86VOlK4QA.png)

Firstly, above process flow can describe how all things work:
1. Cloud Scheduler will send trigger/message on the setup (hourly, daily, weekly,...)
2. Cloud Pub/Sub will consume and send trigger to Cloud Function
3. Cloud Function will process as we scripted

# Step 1: Prepare your own Python script
There are 2 basic components

main.py - store all your code

requirement.txt - store all necessary packages

[function-source.zip](https://github.com/quockhanghrc/Public/files/12081433/function-source.zip)

# Step 2: Create a Pub/Sub topic
Fill basic information as you desired

<img width="368" alt="image" src="https://github.com/quockhanghrc/Public/assets/39180985/bb580cbf-358c-4abf-8cc5-8f50ed98d0fa">


# Step 3: Create a Cloud Function
Environment: Should be 1st gen
For the Trigger, switch to Pub/Sub trigger instead of HTTP

<img width="125" alt="image" src="https://github.com/quockhanghrc/Public/assets/39180985/72f0c098-46fd-4b22-9696-4de4b98f23b4">

For trigger topic, choose previously created Pub/Sub topic

Click Next, in the code section, you can use your own one. Just remember create a function same as entry point. This will be firstly trigger from your script.

<img width="487" alt="image" src="https://github.com/quockhanghrc/Public/assets/39180985/acf83927-ed11-44e6-8d70-05ade199bae8">

Then click Deploy to deploy the Cloud Function. Later, you can use Testing tab to validate your result.

<img width="507" alt="image" src="https://github.com/quockhanghrc/Public/assets/39180985/344292fb-f572-4a30-9101-d449ce320592">

# Step 4: Create a Cloud Schedule

At first part, you can fill your own information. For the frequency, you can refer to [Crontab Guru](https://crontab.guru/) for best fit schedule

<img width="350" alt="image" src="https://github.com/quockhanghrc/Public/assets/39180985/0c801a61-b29a-433d-8013-898542f5967e">

On the next one, remember to choose your previous Pub/Sub topic. The message can be dummy because it just condition to trigger schedule. I didn't process message at this guideline.

<img width="380" alt="image" src="https://github.com/quockhanghrc/Public/assets/39180985/988022ac-d2e9-4979-b12c-872042ec5064">

When done, there will be a Cloud Schedule as below

<img width="908" alt="image" src="https://github.com/quockhanghrc/Public/assets/39180985/5e0f9e69-0d08-4677-9632-163ff816aff0">

Now you can click "Force Run" to start the schedule.
