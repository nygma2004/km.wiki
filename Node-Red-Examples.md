In this page I want to collect my flows and support documents for my Node-Red related projects that I covered in various videos.
Please use the navigation on the right to jump to relevant section.
# Simple Scheduler in Telegram
This flow is part of my Telegram flow in Node-Red that now handles my Node-Red communication with Telegram. I do most of my Node-Red messaging via Telegram, I find it easier than using Dashboard and for Telegram I don't need to open up my server to the Internet.

You can watch the full story of this integration here:

[![Telegram integration](https://img.youtube.com/vi/wR1zWroRtCg/0.jpg)](https://www.youtube.com/watch?v=wR1zWroRtCg)

And the details of this program can be found in this video:

[![Telegram Scheduler](https://img.youtube.com/vi/rfiW2LU0Fbs/0.jpg)](https://www.youtube.com/watch?v=rfiW2LU0Fbs)

First piece is the Scheduler function node that needs to be tied into all the function node that provide the response in Telegram. The Link Out node links to the Telegram Sender node to send the messages out:
````
[
    {
        "id": "b94342b5128f4d65",
        "type": "function",
        "z": "661be9dfd2de4740",
        "name": "Scheduler",
        "func": "// Set the required access for this function here\nvar checklevel = 2;\n\nlet now = new Date();\nlet schedulerdevices = flow.get(\"schedulerdevices\");\n\n// Handle the help request\nif (msg.originalMessage.help) {\n    // only add the help command if the user has access to execute it\n    if (msg.originalMessage.from.accesslevel >= checklevel) {\n        msg.payload.content = msg.payload.content + \"\\r\\nscheduler: Schedule lamps, sockets to turn on/off\";  \n    }\n    return [null,null,msg];\n}\n\n// Check if the current message contains this function\nif (msg.originalMessage.command===\"scheduler\") {\n    // check if the user has access to execute this function\n    if (msg.originalMessage.from.accesslevel >= checklevel) {\n        // user has access to run the \n\n        // Check the user session\n        let sessiondata = flow.get(\"sessiondata\");\n        // Check session data for graph\n        if (sessiondata[msg.originalMessage.from.id].scheduler===undefined) {\n            // no session data so far, it needs to be created\n            sessiondata[msg.originalMessage.from.id].scheduler = {\"step\": 1, \"lastseen\": now.getTime()};\n            sessiondata[msg.originalMessage.from.id].context = \"scheduler\";\n            flow.set(\"sessiondata\",sessiondata);\n            // Add the schedule list \n            msg.payload.content = \"📆 \";\n            let schedules = global.get(\"schedules\", \"file\");\n            if (schedules!==undefined) {\n                if (schedules.length>0) {\n                    msg.payload.content += \"Active schedules:\\r\\n\";\n                    for (let i = 0; i < schedules.length; i++) {\n                        msg.payload.content += schedules[i].name + \" @ \" + schedules[i].timetext + \" -> \" + schedules[i].statetext +\"\\r\\n\";\n\n                    }\n                } else {\n                    msg.payload.content += \"No schedules\\r\\n\";\n                }\n                msg.payload.content += \"\\r\\n\";\n            }\n            // Generate a button for each device\n            msg.payload.content += \"Select a device:\\r\\n\";\n            let keyboard = {\n                keyboard: [],\n                'resize_keyboard': true,\n                'one_time_keyboard': true\n            }\n            for (let i=0; i<schedulerdevices.length; i++) {\n                let newarray = []\n                newarray.push(schedulerdevices[i].name);\n                keyboard.keyboard.push(newarray);\n            }\n            let opts = {\n                reply_to_message_id: msg.originalMessage.messageId,\n                reply_markup: JSON.stringify(keyboard)\n            };\n            msg.payload.options = opts;\n            return [msg,null,null];  \n        } else {\n            if (sessiondata[msg.originalMessage.from.id].scheduler.step === 1) {\n\n                sessiondata[msg.originalMessage.from.id].scheduler.step = 2;\n                sessiondata[msg.originalMessage.from.id].scheduler.lastseen = now.getTime();\n                let device = schedulerdevices.find(item => item.name === msg.payload.content);\n                if (device===undefined) {\n                    msg.payload.content = \"Invalid device, please start again.\";\n                    delete sessiondata[msg.originalMessage.from.id].scheduler;\n                    delete sessiondata[msg.originalMessage.from.id].context;\n                    flow.set(\"sessiondata\", sessiondata);\n                    return [msg, null, null];\n                }\n                sessiondata[msg.originalMessage.from.id].scheduler.device = device;\n                sessiondata[msg.originalMessage.from.id].context = \"scheduler\";\n                flow.set(\"sessiondata\", sessiondata);\n                msg.payload.content = \"📆 Ok, specify time (HH:MM format):\";\n                return [msg, null, null];\n\n            }\n            if (sessiondata[msg.originalMessage.from.id].scheduler.step === 2) {\n\n                sessiondata[msg.originalMessage.from.id].scheduler.step = 3;\n                sessiondata[msg.originalMessage.from.id].scheduler.lastseen = now.getTime();\n                // Interpret the time provided by the user\n                let arr = msg.payload.content.split(\":\");\n                let error = false;\n                if (arr.length!==2) {\n                    error = true;\n                } else {\n                    arr[0]=parseInt(arr[0]);                \n                    arr[1] = parseInt(arr[1]);\n                    if (arr[0]>23) { error = true };\n                    if (arr[1]>59) { error = true }\n                }\n                if (error) {\n                    msg.payload.content = \"Invalid time, please start again\";\n                    delete sessiondata[msg.originalMessage.from.id].scheduler;\n                    delete sessiondata[msg.originalMessage.from.id].context;\n                    flow.set(\"sessiondata\", sessiondata);\n                    return [msg, null, null];\n                }\n                sessiondata[msg.originalMessage.from.id].scheduler.timetext = msg.payload.content;\n                sessiondata[msg.originalMessage.from.id].scheduler.time = arr[0]*60+arr[1];\n                sessiondata[msg.originalMessage.from.id].context = \"scheduler\";\n                flow.set(\"sessiondata\", sessiondata);\n                // generate the buttons for the possible states\n                msg.payload.content = \"📆 Select a state:\\r\\n\";\n                let keyboard = {\n                    keyboard: [],\n                    'resize_keyboard': true,\n                    'one_time_keyboard': true\n                }\n                let device = sessiondata[msg.originalMessage.from.id].scheduler.device\n                for (let i = 0; i < device.options.length; i++) {\n                    let newarray = []\n                    newarray.push(device.options[i].text);\n                    keyboard.keyboard.push(newarray);\n                }\n                let opts = {\n                    reply_to_message_id: msg.originalMessage.messageId,\n                    reply_markup: JSON.stringify(keyboard)\n                };\n                msg.payload.options = opts;\n                return [msg, null, null];\n\n            }\n            if (sessiondata[msg.originalMessage.from.id].scheduler.step === 3) {\n\n                let device = sessiondata[msg.originalMessage.from.id].scheduler.device\n                let state = device.options.find(item => item.text === msg.payload.content);\n                if (state === undefined) {\n                    msg.payload.content = \"Invalid state, please start again.\";\n                    delete sessiondata[msg.originalMessage.from.id].scheduler;\n                    delete sessiondata[msg.originalMessage.from.id].context;\n                    flow.set(\"sessiondata\", sessiondata);\n                    return [msg, null, null];\n                }\n\n                // Save schedule\n                let schedules = global.get(\"schedules\", \"file\");\n                if (schedules===undefined) { schedules=[]; }\n                let newschedule = {\n                    \"chatid\": msg.originalMessage.from.id,\n                    \"name\": device.name,\n                    \"id\": device.id,\n                    \"type\": device.type,\n                    \"time\": sessiondata[msg.originalMessage.from.id].scheduler.time,\n                    \"timetext\": sessiondata[msg.originalMessage.from.id].scheduler.timetext,\n                    \"statetext\": state.text,\n                    \"statevalue\": state.value\n                };\n                msg.payload.content = \"📆 Schedule created:\\r\\n\";\n                msg.payload.content += newschedule.name + \" @ \" + newschedule.timetext + \" -> \" + newschedule.statetext;\n                schedules.push(newschedule);\n                global.set(\"schedules\", schedules, \"file\");\n                delete sessiondata[msg.originalMessage.from.id].scheduler;\n                delete sessiondata[msg.originalMessage.from.id].context;\n                flow.set(\"sessiondata\", sessiondata);\n                return [msg, null, null];\n            }\n        }\n    } else {\n        return [null,msg,null];\n    }\n} else {\n    // pass the message to the next node\n    return [null,null,msg];\n}\n\n\n",
        "outputs": "3",
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 360,
        "y": 2900,
        "wires": [
            [
                "bb58bfabd0b79b07"
            ],
            [
                "3cf389de146de164"
            ],
            [
                "852df5045accc6eb"
            ]
        ],
        "outputLabels": [
            "User has access",
            "Insufficient access",
            "Handover to next node"
        ]
    },
    {
        "id": "bb58bfabd0b79b07",
        "type": "link out",
        "z": "661be9dfd2de4740",
        "name": "",
        "mode": "link",
        "links": [
            "82332965f25e893c"
        ],
        "x": 515,
        "y": 2880,
        "wires": []
    }
]
````

And this flow below sets up the Scheduler config and also provides the actual scheduling (sending Telegram notifications out and sending in my case the MQTT messages out). As above the Link Out node links to Telegram Sender node to send the messages out:
````
[
    {
        "id": "9cddb30e46e3f9ec",
        "type": "comment",
        "z": "661be9dfd2de4740",
        "name": "Telegram Scheduler",
        "info": "",
        "x": 2220,
        "y": 2080,
        "wires": []
    },
    {
        "id": "802b4b90a99c2de9",
        "type": "inject",
        "z": "661be9dfd2de4740",
        "name": "Config",
        "props": [
            {
                "p": "payload"
            }
        ],
        "repeat": "",
        "crontab": "",
        "once": true,
        "onceDelay": 0.1,
        "topic": "",
        "payload": "[{\"name\":\"Pool heater relay 2\",\"type\":\"mqtt\",\"id\":\"/poolheater/relay2\",\"options\":[{\"text\":\"On\",\"value\":1},{\"text\":\"Off\",\"value\":0}]},{\"name\":\"Pool heater relay 1\",\"type\":\"mqtt\",\"id\":\"/poolheater/relay1\",\"options\":[{\"text\":\"On\",\"value\":1},{\"text\":\"Off\",\"value\":0}]},{\"name\":\"Planter\",\"type\":\"mqtt\",\"id\":\"/planter/gpio/12\",\"options\":[{\"text\":\"On\",\"value\":1},{\"text\":\"Off\",\"value\":0}]}]",
        "payloadType": "json",
        "x": 2250,
        "y": 2140,
        "wires": [
            [
                "a6a8211341dcafe8"
            ]
        ]
    },
    {
        "id": "a6a8211341dcafe8",
        "type": "change",
        "z": "661be9dfd2de4740",
        "name": "Store config",
        "rules": [
            {
                "t": "set",
                "p": "schedulerdevices",
                "pt": "flow",
                "to": "payload",
                "tot": "msg"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 2430,
        "y": 2140,
        "wires": [
            []
        ]
    },
    {
        "id": "482aaf1874b5100d",
        "type": "function",
        "z": "661be9dfd2de4740",
        "name": "Monitor Scheduler",
        "func": "let schedules = global.get(\"schedules\", \"file\");\nlet now = new Date();\n\n// Exit if there are not subscriptions in the system\nif (schedules===undefined) {\n    node.status({fill:\"grey\",shape:\"ring\",text:\"No schedules\"});\n    return null;\n}\n\nvar output = [];\n\nvar hour = \"00000\" + now.getHours();\nvar minute = \"00000\" + now.getMinutes();\nhour = hour.substring(hour.length - 2, hour.length);\nminute = minute.substring(minute.length - 2, minute.length);\nnow = now.getHours()*60+now.getMinutes();\n\n\n\nfor (let i = schedules.length-1; i>=0; i--) {\n    if (now===schedules[i].time) {\n        output.push(schedules[i]);\n        msg.payload = schedules[i];\n        schedules.splice(i,1);\n        global.set(\"schedules\", schedules, \"file\");\n        // Send message one-by-one\n        node.send(msg);\n    }\n}\n\nif (output.length === 0) {\n    node.status({fill:\"yellow\",shape:\"ring\",text:now + \" | \" + hour + \":\"+minute +  \" | Nothing to schedule \"});\n    return null;\n} else {\n    node.status({fill:\"green\",shape:\"ring\",text:now + \" | \" + hour + \":\"+minute +  \" | \"+output.length+\" message(s) sent\"});\n    return null;\n    // return [output];\n}\n\n",
        "outputs": 1,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 2490,
        "y": 2200,
        "wires": [
            [
                "354de93ad8facfe5",
                "88e54179b0bb369e"
            ]
        ]
    },
    {
        "id": "c26db04a8bda2292",
        "type": "inject",
        "z": "661be9dfd2de4740",
        "name": "",
        "props": [
            {
                "p": "payload"
            },
            {
                "p": "topic",
                "vt": "str"
            }
        ],
        "repeat": "60",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "payloadType": "date",
        "x": 2270,
        "y": 2200,
        "wires": [
            [
                "482aaf1874b5100d"
            ]
        ]
    },
    {
        "id": "354de93ad8facfe5",
        "type": "switch",
        "z": "661be9dfd2de4740",
        "name": "",
        "property": "payload.type",
        "propertyType": "msg",
        "rules": [
            {
                "t": "eq",
                "v": "mqtt",
                "vt": "str"
            }
        ],
        "checkall": "true",
        "repair": false,
        "outputs": 1,
        "x": 2710,
        "y": 2240,
        "wires": [
            [
                "bf91d13f1b287858"
            ]
        ]
    },
    {
        "id": "88e54179b0bb369e",
        "type": "function",
        "z": "661be9dfd2de4740",
        "name": "Telegram message",
        "func": "msg.payload = { \"chatId\": msg.payload.chatid, \"type\": \"message\", \"content\": \"📆 Schedule executed: \"+ msg.payload.name + \" -> \"+ msg.payload.statetext };\nreturn msg;\n",
        "outputs": 1,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 2750,
        "y": 2160,
        "wires": [
            [
                "16965b4b7748b185"
            ]
        ]
    },
    {
        "id": "16965b4b7748b185",
        "type": "link out",
        "z": "661be9dfd2de4740",
        "name": "",
        "mode": "link",
        "links": [
            "82332965f25e893c"
        ],
        "x": 2915,
        "y": 2160,
        "wires": []
    },
    {
        "id": "072a1fdff9f259a1",
        "type": "mqtt out",
        "z": "661be9dfd2de4740",
        "name": "MQTT out",
        "topic": "",
        "qos": "0",
        "retain": "false",
        "respTopic": "",
        "contentType": "",
        "userProps": "",
        "correl": "",
        "expiry": "",
        "broker": "4ab53a892fcbe5fa",
        "x": 3080,
        "y": 2240,
        "wires": []
    },
    {
        "id": "bf91d13f1b287858",
        "type": "change",
        "z": "661be9dfd2de4740",
        "name": "MQTT message",
        "rules": [
            {
                "t": "set",
                "p": "topic",
                "pt": "msg",
                "to": "payload.id",
                "tot": "msg"
            },
            {
                "t": "set",
                "p": "payload",
                "pt": "msg",
                "to": "payload.statevalue",
                "tot": "msg"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 2900,
        "y": 2240,
        "wires": [
            [
                "072a1fdff9f259a1"
            ]
        ]
    },
    {
        "id": "4ab53a892fcbe5fa",
        "type": "mqtt-broker",
        "name": "Local Broker",
        "broker": "127.0.0.1",
        "port": "1883",
        "clientid": "NodeRed",
        "autoConnect": true,
        "usetls": false,
        "protocolVersion": "4",
        "keepalive": "60",
        "cleansession": true,
        "birthTopic": "",
        "birthQos": "0",
        "birthPayload": "",
        "birthMsg": {},
        "closeTopic": "",
        "closeQos": "0",
        "closePayload": "",
        "closeMsg": {},
        "willTopic": "",
        "willQos": "0",
        "willPayload": "",
        "willMsg": {},
        "sessionExpiry": ""
    }
]
````
