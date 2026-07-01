Checkpoint 1
What data type is each value in assistant-profile.json?

student_name: string
grade_level: number
favorite_subject: string array
uses_voice_mode: boolean
daily_study_minutes: object
easy_class: string
semi_challenging_class: string
hard_course: string


Checkpoint 2
Did jq change the meaning of the JSON?
What did jq change?
Why is pretty-printed JSON easier for humans to read?

jq did not change the meaning of the JSON, only reformatting the data for us to read. Pretty-printed JSON is easier for humans to read beacause it is seperated into clear, coherent lines for us to read at an easier pace.


Checkpoint 3
Why might an API send compact JSON instead of pretty JSON?
Is compact JSON different data, or just different formatting?
Which version would you rather debug: pretty or compact?

An API might send compact JSON instead of pretty JSON to reduce the amount of space taken up while also speeding up run times. Compact JSON is just JSON but formatted differently; while compact JSON is easier for computers to read, pretty JSON is easier for humans to read, allowing us to debug the code with ease of access.


Checkpoint 4
What does [0] mean?
Why is the first item not [1]?
What command would show the second favorite tool?

Zero corresponds to the first item in the array. The first item is not one because the computer starts counting up from zero. 

The command `jq .favorite_tools[1] assistant-profile.json` would correspond to the second item in the list.


Checkpoint 5
What is the difference between jq .student_name and jq -r .student_name?
Why might raw output be useful in a shell script?


A difference between `jq .student_name` and `jq -r .student_name` is that `jq.student_name` prints the value in a JSON format while `jq -r .student_name assistant-profile.json` pritns the value in the format of raw text.

Checkpoint 6
What does nesting mean in JSON?
Why does .preferences.response_style need two names separated by a dot?
What command would extract only max_answer_length?

In JSON, nesting refers to any values listed under an object. `.prefereferences.response_style` needs two names seperated by a dot because each dot represents what current directory you are in. The first dot says, wherever I am right now, go to preferences, and the second dot says, from preferences, go to response_style.
The command `jq .preferences.max_answer_length assistant-profile.json` would extract only max_answer_length.

Checkpoint 7
Which mistake gave you the clearest error message?
Which mistake gave you the most confusing error message?
Why do computers reject JSON that humans can still sort of understand?

The missing colon after a key gave me the clearest error message because it pointed to the exact place where JSON expected a colon. The most confusing error message came from deleting one closing brace because the problem was earlier, but the error showed up near the end of the file.
Computers reject JSON that humans can still sort of understand because the computer requires specific formatting in order for it to understand the data being provided.
