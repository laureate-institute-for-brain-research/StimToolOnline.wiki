# URL Link:
https://tasks.laureateinstitute.org/

This is the url to the production version.

# Structure
The overall design of how SimToolOnline was build is somewhat similar to the python version of StimTool, at least for the newer tasks.

The main software components used to make this application work is:
* [node.js](https://nodejs.org/)- used for the backend runtime to run the application
* [express](https://expressjs.com/) - used as the backend framework.
* [PsychoJS](https://psychopy.github.io/psychojs/) - the library used for creating the task experiments.
  ** Worth noting that some experiments might not use PsychoJS, and that after some point in 2018/2019, the code structure was changed to closely match the python version.

# Code Structure:

## Single Task
Throughout the codebase, it may look a little messy and that's because in the beginning, I didn't know for sure how things should be really setup. but regarding 'new' task, the setup is straightforward.

Each task has it's own:
- .js file
- .html file
- a .json 'run' file.

They are also held together in their own folder.
For example, the cooperation task is located here:

`/public/js/tasks/cooperation_task`

The js file for this task is located in:

`/public/js/tasks/cooperation_task/cooperation_task.js`

The html file:

`/public/js/tasks/cooperation_task/index.html`


## Single Study.
A 'study' in this meaning is a json file that has includes the 'name', 'order', and various other perimenters.
This are placed here:
`/public/study/`

When creating a new study, you must also add an option in the root `index.html`
This is so that the study is selectable in the home page.
The value of the option must match with the name of the json file.

For example for the 'WB_Pilot' study, the json file path is:
`/public/study/WB_Pilot_T1.json` so the value of the option must be `WB_Pilot` like so:
```
<option value="WB_Pilot">WB_Pilot</option>
```

The string after the '_' is used for the session id. Regardless of study, there should be a session param.


## Order in study
Like the python version where an study administrator can just select the .schedule file to run a series of tasks, the study .json file has an 'order' array element that has links of each tasks. Here is an example:
```json
 "order": [
        "/?index=0&task=social_media&run=Pilot_R1.json",
        "/?index=1&task=blind_dating&run=Pilot_R1.json",
        "/?index=2&task=emotional_faces&run=Pilot_R1.json",
        "/?index=3&task=cooperation_task&run=Pilot_R1.json",
        "/?index=3&task=cooperation_task&run=Pilot_R2.json",
        "/completed?"
    ],
```

Notice each url parameter has an index, task and run parameter.
* index parameter: this is used by the backend to know which 'element' the task is so that when it increents the index, it jumps to the next link. See the '/link' api route on how this works.
* task parameter: this is the name of the task folder. When this parameter exists in the route, the backend sends over the index.html path. See line 1309 in `api.js` file: 
```js
fs.readFile(`public/js/tasks/${task}/index.html`, function(err, data) {
            // Write Header
            res.writeHead(200, {
                'Content-Type': 'text/html'
            });
            // Wrte Body
            res.write(data);
            res.end();
        });
```
* run parameter: Each task needs their run json (configuration) file. This similar to the python version where a task has an associated 'run_schedule'. Well, in the js version, it uses .json where it points to the schedule path and the instruction schedule for that run. (similar to the python version of the .PARAMS file.)



# Task - in Depth

## Schedule
A task experiment is usually a sequence of trials so a task usually follows a schedule. This 'schedule' is just a .csv' file that has information regarding things happening about the trial. For instance in a simple task where an image is presented on the screen followed by a specific audio, the schedule could be a .csv, where each row is a task and on each row has a path to the image and a path to the audio.

That is what the schedule file is used for.

## Resources
Task needs resources. resources being the image or audio used in the task. In PsychoJS, resources are first loaded and then kept on client side once they are ready for use. This is so that during a trial, the tasks doesn't stop or 'wait' to get a response from the server. This might hinder experiment results since some of the task rely on recorded reaction time.

In PsychoJS, loading resources is simply an dictionary array where the the only keys are the 'name' and the 'value'. See example:
```js
var resources = [
	{ name: 'practice_schedule.csv', path: '/js/tasks/cooperation_task/practice_schedule.csv' },
	{ name: 'faces_paths.csv', path: '/js/tasks/cooperation_task/faces_paths.csv' }, // faces lists
	{ name: 'PRACTICE_ready', path: '/js/tasks/cooperation_task/media/instructions/Slide15.jpeg' },
	{ name: 'PRACTICE_ready_audio.mp3', path: '/js/tasks/cooperation_task/media/instructions_audio/Slide15.mp3'},
	{ name: 'MAIN_ready', path: '/js/tasks/cooperation_task/media/instructions/Slide16.jpeg' },
	{ name: 'MAIN_ready_audio.mp3', path: '/js/tasks/cooperation_task/media/instructions_audio/Slide16.mp3'},
	{ name: 'BEGIN_slide', path: '/js/tasks/cooperation_task/media/instructions/Slide17.jpeg' },
	{ name: 'positive_face', path: '/js/tasks/cooperation_task/media/green_smile.png' },
	{ name: 'negative_face', path: '/js/tasks/cooperation_task/media/red_sad.png' },
	{ name: 'neutral_face', path: '/js/tasks/cooperation_task/media/neutral_face.png' },
	{ name: 'neutral_sound.mp3', path: '/js/tasks/cooperation_task/media/neutral_sound.mp3'}
]
```
Resources can be hard coded as you see in the example but sometimes resources are dependent on the run. That is why in some task, after it reads the configuration file, it pushes information to the resources variable. See line 171 to 177 in the cooperation_task.js file:

```js
if (obj.instruct_slide && obj.instruct_slide != '\n'){
   resources.push({ name: obj.instruct_slide, path: obj.instruct_slide })
}

if (obj.audio_path && obj.audio_path != '\n'){
   resources.push({ name: obj.audio_path, path: obj.audio_path })
}
``` 

Tip: Try to reduce as much resources needed to load. The more resource you load, you're relying on the client to hand those resources which they may or may not have the space.

# Schedule within a schedule.
Because javascript is asynchronous, what happens within the task has to have a schedule.
In fact the breakdown of most of these tasks are all just schedules within schedules.

For instance in a single task the first thing added to the main psychoJS schedule is the initial dialog, then the instruction schedule.
A practice schedule if used, the ready schedule and then finally the actual main schedule.

Within the schedules, PsychoJS follows on function routines. These function routines are the what get called following the schedule.
Depending on the the task you can add as many routines as you see fit but the routines that are there are:
- importContions
- RoutineBegin
- RoutineEachFrame
- RoutineEnd
- endLoopIteration

When a routine is called it must return either a `Scheduler.Event.NEXT` or `Scheduler.Event.FLIP_REPEAT`.
- Scheduler.Event.NEXT is used when you want the routine to end and then go to the next routine
- Scheduler.Event.FLIP_REPEAT is used when you want the routine to keep repeating. This is used during RoutineEachFrame and is what I think as the 'magic' that happens in how a task is run because each function call is a 'frame'. Understanding this will help tremendously in how a task works

# Classes
psychoJS classes in the [visual module](https://psychopy.github.io/psychojs/module-visual.html) is how things are presented are presented on the screen. This is similar to the classes in the python counterpart. 

## Text
How to show a text on the screen:

1. Initialize the TextStim Class:
```
g.text_game_number  = new visual.TextStim({
   win: psychoJS.window,
   name: 'text_game_number',
   text: 'Game Number:', alignHoriz: 'left',
   font: 'Arial',
   units: 'norm',
   pos: [-0.95, 0.9], height: 0.06, wrapWidth: undefined, ori: 0,
   color: new util.Color('white'), opacity: 1,
   depth: 0.0
});
```
During initialization, you can set the parameters for the class object. See the [API](https://psychopy.github.io/psychojs/TextStim.html) for more information and what other parameters are available.

2. set draw
In a function routine, call: `g.text_game_number.setAutoDraw(true)`. Notice in a that we are only setting auto draw whereas in python we would call `draw()`. This is because since a function is called for each frame, we set the text to auto draw on the screen on each function call.
 
See the api for other classes.

# Output Data
Output data is handled by the `/save` route. [Line 161](https://github.com/laureate-institute-for-brain-research/StimToolOnline/blob/main/stimtoolapi.js#L161). 
During the task I have a function called sendData():
```js
function sendData() {
   $.ajax({
      type: "POST",
      url: '/save',
      data: {
         "trials_data": trials_data,
         "expInfo": expInfo
      },
      dataType: 'JSON',
      success: function(data) {
         console.log(data)
      }
   })
}
```
In any routine i just call `sendData()`. Usually at the end of a single trial (the blockRoutineEnd) routine.
And what gets send is the trials_data variable which is an array of dictionary rows added by the [mark_event()](https://github.com/laureate-institute-for-brain-research/StimToolOnline/blob/main/public/js/StimToolLib.js#L126).

Similar to the python version, when adding 'marking an event, call the mark event function and supply it with the globalClock, trial index, trial type event type, response time, response and result value.

This trials_data then gets written to a file on the backend where it places in DataSink. under StimToolOnline. The folder it get saved to is the name of the study.

The filename includes the subject id, the time point, and date timestamp of when the task was run. If a subject is running a task, this file gets updated throughout the trial. This way, if the task run ends abruptly for some reason (maybe network disconnect or subject closes window), the data is ther from the last sendData() function call in the task routine.


## Conclusion
What's helped for me is to just look at the example code and understanding what the line is doing. This probably a better help in trying to understand how it works usually better then reading a set of instructions like this one -_-
