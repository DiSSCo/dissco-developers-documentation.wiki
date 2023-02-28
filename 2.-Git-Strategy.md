# Git Strategy

To keep our work structured and neatly organized, we use Git as the main software for storing our projects’ code and other types of files. Git is a software that offers a variety of functionalities built upon the base of file storage. With these functionalities we can retain an insight in every developer’s contributions to projects and review these with ease. Reviewing is important because of checking for the code validity, but also for learning from each other’s work. 

## Trunk-Based Development

A ‘trunk’ can be related to that of a tree, it is the basis whereupon a tree grows. The same goes for Git branches. The main branch, sometimes called master, is the trunk of a Git repository. The trunk can grow over time with the introduction of new features that are merged from different branches. The difference between trunk based development over other branching models is the way branches are being handled. A branch from the trunk is short lived and specially created for building a feature out of a user story. This means branches will exist for specific items that can be developed over a short period of time.

A summary:

> "A source-control branching model, where developers collaborate on code in a single branch called ‘trunk’ *, resist any pressure to create other long-lived development branches by employing documented techniques. They therefore avoid merge hell, do not break the build, and live happily ever after." (Hammant, 2020)

During development we will make use of trunk based development to control our way of handling branches and workflows.
The method states we use:

* A trunk branch called ‘main’ as the basis of a repository (not “master”)
* Short lived branches based upon handable user stories
* A release branch that contains stable releases of the repository’s software

Following these guidelines we have created a manifest on how to work with Git according to trunk based development. 


# GitHub

GitHub is a website for using Git. It is basically a front-end for skipping through the different repositories inside a project. It also provides useful functions for interacting with repositories. Especially creating and collaborating on pull requests is very useful. Different developers can commit and comment on each other’s code that allows for quick reviewing. Merging is another functionality that can easily be executed via GitHub.

All projects should be publicly available on the [GitHub DiSSCo Organisation page](https://github.com/dissco). Make sure you are added to this organisation as soon as possible.

## Creating a New Repository

We can create a new repository with GitHub. When creating a new repository in Git, the name of the repository can be determined by the name of the application as stated by the product owner. A newly created repository always contains one basic branch we call ‘main’. This branch is the trunk of the repository and will be the parent for all newly created branches.

A new repository should always contain a certain set of files that can automatically (or manually) be added to the main branch. These files include:

* A .gitignore file
* A README.md file
* A LICENCE file

The gitignore file is mandatory. Even if the project does not make use of it, it will still indicate to other developers the repository does not negate anything specific.

The purpose of the README file is to give a general description of the application that is being built using the repository.
A standard README file could include:

* The purpose of the application
* Requirements
* A basic explanation on how to use the application
* Usable parameters
* How to install

## GitHub Desktop
GitHub Desktop is an application you can install on your local system and lets you create commits with ease. Due to the visual text editor, writing commits is much less of a pain than the terminal equivalent. Furthermore, GitHub Desktop will allow you to look into your commit history, see changes to files and push your commits to your working branch. There is unofficial support for a Linux version of GitHub desktop [here](https://gist.github.com/berkorbay/6feda478a00b0432d13f1fc0a50467f1). 

## GitHub Actions

GitHub actions are driven by workflows. We use GitHub actions to assess code quality, identify vulnerabilities, and to push code to the Elastic Container Registry on AWS. 

To set up GitHub actions, create a build.yaml file with the following path: .github/workflows. The [build.yaml](https://github.com/DiSSCo/dissco-core-backend/blob/209b5b70d7faeec0cf633679d2330ecf52422871/.github/workflows/build.yaml) file here is a good example of what needs to be implemented. 

A push to main or an open pull request will trigger the actions. The first action is to build the pushed project and run all unit tests. Upon a successful build and run, our quality checker SonarCloud will run its quality analysis on the code and verify test coverage. 

### Code Quality Checking with SonarCloud

Within DiSSCo, we use the tool [SonarCloud](https://www.sonarsource.com/products/sonarcloud/?gads_campaign=SC-Class04-Brand&gads_ad_group=SonarCloud&gads_keyword=sonarcloud&gclid=Cj0KCQiA14WdBhD8ARIsANao07hbVoSyAUY7ceuy_w2hlQJ4xq61Sfw6noxoP6Pj9UGjppaJd678zx0aAj4SEALw_wcB) as a code quality checker. SonarCloud scans code for security vulnerabilities and maintainability issues, such as 
Within DiSSCo, we expect all SonarCloud issues to be resolved before merging . SonarCloud analysis is triggered by the GitHub actions described in the previous section. You can also run Sonar code checks as you code using the [SonarLint IDE Extension](https://www.sonarsource.com/products/sonarlint/?gads_campaign=SL-Class04-Brand&gads_ad_group=SonarLint&gads_keyword=sonarlint&gclid=Cj0KCQiA14WdBhD8ARIsANao07hijVNOFGJl-zrxsk9E_JboWrMd_Ju0Wf_b-0E0zzd_PqloJiQR3ssaAuU5EALw_wcB).

In Java, the following plugins and dependencies are required in your pom.xml to set up SonarCloud:

`
<properties>    
    <sonar.organization>dissco</sonar.organization>
    <sonar.host.url>https://sonarcloud.io</sonar.host.url>
    <sonar.coverage.jacoco.xmlReportPaths>
        ../app-it/target/site/jacoco-aggregate/jacoco.xml 
    </sonar.coverage.jacoco.xmlReportPaths>
</properties>

<plugin>
  <artifactId>maven-failsafe-plugin</artifactId>
  <configuration>
    <useSystemClassLoader>false</useSystemClassLoader>
  </configuration>
</plugin>

<plugin>
        <groupId>org.jacoco</groupId>
        <artifactId>jacoco-maven-plugin</artifactId>
        <version>0.8.7</version>
        <executions>
          <execution>
            <id>prepare-agent</id>
            <goals>
              <goal>prepare-agent</goal>
            </goals>
          </execution>
          <execution>
            <id>prepare-agent-integration</id>
            <goals>
              <goal>prepare-agent-integration</goal>
            </goals>
          </execution>
          <execution>
            <id>report</id>
            <phase>prepare-package</phase>
            <goals>
              <goal>report</goal>
            </goals>
          </execution>
          <execution>
            <id>report-integration</id>
            <goals>
              <goal>report-integration</goal>
            </goals>
          </execution>
        </executions
</plugin>
`

In JavaScript, create a [sonar-project.properties](https://github.com/DiSSCo/BiCIKL-Linkages-front-end/blob/8fb114974562a79e6522e0ca8185e11e20215bc9/sonar-project.properties) file in the root directory of your project.


### Vulnerability Scanning With Trivy

[Trivy](https://trivy.dev/) is an open-source tool that scans a project for vulnerabilities. It checks your Software Bill of Materials using an up to-date Common Vulnerabilities and Exposures database. You can scan an image locally as well as incorporating Trivy into your GitHub workflow. 









