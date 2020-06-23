# Frontend Routes
The CWC components are organized in the following way:
- `Root`
  - `Contraption`
    - `Concenter`
    - (Main entry point for content)
    - `Conclusion`

The below routes, housed in `Contraption`, confer the generated content in between `Concenter` and `Conclusion`.
- `/`
  - `Splash`
- `/signin`
  - `SignInForm`
- `/signup`
  - `SignUpForm`
- `/coffee_times`
  - `CoffeeSchedule`
    - `CoffeeScheduleEvent`
- `/coffee_times/:confabId`
  - `CoffeeEventDetail`
- `/create_confab`
  - `ConfabForm`
- `/profile`
  - `ConfidantPage`
- `/profile/history`
  - `ConfidantPage`
  - `CoffeeScheduleEvent`

The below routes are functional components housed in the footer for minor content changes there.
- `/about`
  - `About`
- `/terms`
  - `Terms`
- `/privacy`
  - `Privacy`
