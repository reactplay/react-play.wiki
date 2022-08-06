This page will hold various different design proposals. Every proposal listed here will be linked to `Feature Request`

# Play Management

## Idea
The main idea comes from the fact that the `react-play` is getting recognized and reaches more people at an exponential speed. This creates the challenge of making the application more modular and manageable.  Now the need has arrived to take the application to another phase and make it more controlled. A few of the current challenges are listed here.
  - More the play, harder to manage
  - Currently, the play creation blast radius is too high
  - ~~No specific workflow for play creation~~ :heavy_check_mark:
  - ~~No authentication for play creation~~ :heavy_check_mark:
  - No authentication for play modification
  - The environment is not totally controlled
  - ~~No automated workflow exists to reduce manual intervention~~ :heavy_check_mark:

## Modules
- [react-play](https://github.com/reactplay/react-play) : Holds main web application
- [react-play-store](https://github.com/reactplay/react-play-store): Holds all individual play components. This creates isolation from container application
- [create-react-play](https://github.com/reactplay/create-react-play): Backbone of the application to manage the entire infrastructure 
- [docs](https://github.com/reactplay/docs): Holds all context sensitive/insensitive documentations
- Automation : TBD
- Health check: TBD


## High-level idea
![action_flow](https://user-images.githubusercontent.com/7145967/183263953-502b24d1-fafc-4249-a6d4-0bcfacf2cee9.jpg)
