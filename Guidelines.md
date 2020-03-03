### Important
After forking this project, change your README.md badges to point to your repository.
**Code Coverage badge MUST be changed**

To update your code coverage go to [Codecov](https://codecov.io/gh/) activate your project, copy the Repository Upload Token and add it to [Secrets](https://github.com/socialsoftware/quizzes-tutor/settings/secrets) with the name CODECOV_TOKEN

### Recommend IDE:
* For backend - [IntelliJ](https://www.jetbrains.com/idea/download) (There is an ultimate version freely available to students)
* For frontend - [Webstorm](https://www.jetbrains.com/webstorm/download) (Free to students)

### IDE Configuration
* Make sure to use SonarLint in IntelliJ
* Make sure to use prettier in your frontend IDE
* To use Spring-boot live reload in IntelliJ go to File>Settings>Build, Execution, Deployment>Compiler and check "Build project automatically"

### SSH
Always use ssh to clone, pull, push, etc. To configure ssh:
* ssh-keygen
* cat ~/.ssh/id_rsa.pub
* Add to [https://github.com/settings/keys](https://github.com/settings/keys)