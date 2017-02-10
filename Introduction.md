## Glossary

Before you get start, you should know about some concepts in XiamiAutoSign.

In XiamiAutoSync, automation workflows are organized in the form of `routine`. 

A `routine` is a group of `action`. An `action` could be one of below: 

- Click on one html element
- Input in one html element

`Actions` in one `routine` should be related, and you **cannot change the url manually during `routine` execution** (while url changes caused by `actions` like clicking can be handled). You can only assign url manually for once at every `routine` starts.

## Config.json Structure

- System configuration
- Routine list
    - Routine
        - Action
        - Action
    - Routine

