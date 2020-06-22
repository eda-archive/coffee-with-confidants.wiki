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
                    location_id: 1,
                    is_host: true
                },
                8675: {
                    id: 8675,
                    username: "12hunter",
                    email: "actual_best_name_ever@fakemail.com",
                    location_id: 2,
                    is_host: false
                }, ...
            },
            confabs: {
                17: {
                    id: 17,
                    host_id: 309,
                    description: "Wake up, get up, get out there!",
                    max_capacity: 3,
                    start_time: 2020-07-02 18:00:00,
                    end_time: 2020-07-02 20:00:00
                },
                38: {
                    id: 38,
                    host_id: 762,
                    description: "Use your mind, not your heart, to brew the coffee.",
                    max_capacity: 6,
                    start_time: 2020-08-11 18:00:00,
                    end_time: 2020-08-11 20:00:00
                }, ...
            },
            conflations: {
                416: {
                    id: 416,
                    attendee_id: 4963,
                    confab_id: 17
                },
                235: {
                    id: 235,
                    attendee_id: 4963,
                    confab_id: 38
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