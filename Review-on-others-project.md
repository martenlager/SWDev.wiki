* Installation was easy, ant worked fine. It is bad practice to commit libraries directly to the repository, they could have used a dependency manager, e.g. ant-ivy.
* The program does not work by running the ant script with ant run since the output is not printed until the user has submitted input, there is already an active issue on that.
* There are plenty of room for improvements in the code, we submitted a patch for some minor things. Otherwise their project do not implement the full pig latin specification, vowels in the beginning of the sentence is not supported.
