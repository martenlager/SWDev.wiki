## Iteration 1 ##

We had various background expertise on version control systems. There was some problems installing the tools on Mac, which was eventually solved. For the rest, everything was easy.

## Iteration 2 ##

We started by organizing and aligning our thoughts on our features and broadly setting a goal for the next hours. All features were added as enhancements in the issue tracker. We each pulled tasks from the issue tracker but also had an ordered scope on the white board.

We wrote tests first but we did write our own tests. We worked individually. One of us had not worked with unit tests before. His reflection is that this looks to be a very effective means of catching many errors early on.

Eventually work overlapped and we had to deal with merge conflicts. At one point we had files that were renamed and modified. In version control the files were deleted rather than moved which caused some headache.

## Iteration 3 ##
This iteration was started with some refactorings of what one us thought was not clean code. This lead to a discussion on what was clean code. There was no consensus on what clean code really means, we think there might be a conflict between clean code and readability. In the end we decided that the specific refactorings were reasonable.

We used feature branches in this iteration, they were slightly annoying to get started with, but easy once we got used to it.

One of the authors forgot to run the tests before a pull request, this was not caught by the reviewer either. This type of issue should be caught automatically by the continuous integration server.

We tried unit test code coverage using IntelliJ code coverage tool, the result was 100% coverage on everything but the main method.

We tried cyclomatic complexity using MetricsReloaded for IntelliJ, the worst cyclomatic complexity for methods was 6 for the pig latin word translator method, and average method complexity was 2. This information is quite useless.

## Iteration 4 ##
In iteration 4, we set up travis. We also tested adding some code with errors, resulting in e-mail notifications about the broken code. After fixing the errors, e-mail notifications were received from Travis about the Passing of the tests. Initially when setting up Travis, there were some problems with using Java v8 (Travis had default support for v7), but this was fixed by setting v8 in the .travis.yml-file.

We have tested another team's product, and sent them a review.

We think it was good assignments, and decent level on them. We did the optional task of code coverage. It was straight forward for one of us.

Possibly the assignments could be improved by adding e.g. user guidelines for e.g. git (giving more advanced guidelines than the ones in the slides from the lectures).

We consider the assignment as complete.