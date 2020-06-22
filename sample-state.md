# Sample State
    {
        entities: {
            conurbations: {
                1: {
                    id: 1,
                    name: "San Francisco Bay Area, California"
                },
                2: {
                    id: 2,
                    name: "Phoenix Desert Metropolis, Arizona"
                }, ...
            },
            confidants: {
                309: {
                    id: 309,
                    username: "hunter12",
                    email: "hunter12_best_name_ever@fakemail.com",
                    locationId: 1,
                    isHost: true
                },
                8675: {
                    id: 8675,
                    username: "12hunter",
                    email: "actual_best_name_ever@fakemail.com",
                    locationId: 2,
                    isHost: false
                }, ...
            },
            confabs: {
                17: {
                    id: 17,
                    hostId: 309,
                    description: "Wake up, get up, get out there!",
                    maxCapacity: 3,
                    startTime: 2020-07-02 18:00:00,
                    endTime: 2020-07-02 20:00:00
                },
                38: {
                    id: 38,
                    hostId: 762,
                    description: "Use your mind, not your heart, to brew the coffee.",
                    maxCapacity: 6,
                    startTime: 2020-08-11 18:00:00,
                    endTime: 2020-08-11 20:00:00
                }, ...
            },
            conflations: {
                416: {
                    id: 416,
                    attendeeId: 4963,
                    confabId: 17
                },
                235: {
                    id: 235,
                    attendeeId: 4963,
                    confabId: 38
                }, ...
            }
        },
        ui: {
            loading: true/false,
            ...
        },
        errors: {
            login: ["That username and password combination could not be found. Please try again!"],
            signup: ["You have entered an invalid username, an invalid password, or both. Please try again!"],
            timeOverlap: ["You cannot create a confab during another confab. Please try again!"],
            ...
        }
        session: { currentUserId: 12357 }
    }