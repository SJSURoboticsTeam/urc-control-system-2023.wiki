### Micromod
* This is a stand along microprocessor with pins broken out into a m.2 configuration which can easily be plugged into a our custom made stand along dev board
    * Why do this?
        * This allows us to use any microprocessor that we want to while only needing to support the boards firmware
        * Allows for us to adapt to different levels of microprocessors and switch based to currently cheaper/more available microproccesors

### Dev Board
* This is any board which can house or does house a microcontroller
* The Electrcial team creates their own custom made dev boards which have a m.2 connector on them which allows us to plug in and out our different micromods

### Libhal
* HAL stands for Hardware Abstraction Layer
* What is Abstraction?
    * The main goal of abstraction is to handle complexity by hiding unnecessary details from the user
* Goal of Libhal is to abstract away a lot of the things that go behind the scenes. For example:
    * The developers (us) do not need to know exactly how to write to a particular address on the microcontroller. We can simply call hal::write(address, thingToWrite) without knowing the underlinying implementation

### Git Related Terminology
* Local and Remote Repositories: 
    * Local repositories are repositories that reside on the computers of the team members
    * Remote repositories are repositories that are hosted on a server and that are accessable to all the team members. This server could be in GitHub or in BitBucket or anything. In our case, it is in GitHub. 
* Branches
    * These are isolated copies of "repositories" which you can edit code in, push to, and do whatever else you want/need to do
    * You store them in the same repository as the "main" branch but again is completely isolated and when you are done you can merge those changes into the main branch
    * This is called feature branching, where you create a new branch for each feature you get tasked to and you complete that task, make sure it works, then "merge" it into the main branch when you are don testing
* Clone a repo
    * Cloning a repo simply means to copy the contents of the remote repository into your personal computer, in order to make changes. 
* Merging Branches
    * After creating branches, you can "merge" your code back with the main branch or with other branches in order to test and see if your code is compatable with the other work that is being done simultaneously to yours. 




