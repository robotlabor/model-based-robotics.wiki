# Installation from source

## Proejct descriptions
The following project describes the robot kinematic metamodel:
- hu.sze.aut.robotics.robot.kinematic.description.model
The following projects are related to the Xtext-based text editor built on the kinematic metamodel:
- hu.sze.aut.robot.kinematic.kinematicdsl.parent
- hu.sze.aut.robot.kinematic.kinematicdsl
- hu.sze.aut.robot.kinematic.kinematicdsl.tests
- hu.sze.aut.robot.kinematic.kinematicdsl.ide
- hu.sze.aut.robot.kinematic.kinematicdsl.parent.target
- hu.sze.aut.robot.kinematic.kinematicdsl.parent.ui
- hu.sze.aut.robot.kinematic.kinematicdsl.parent.ui.tests

## Installation steps

Clone the repository to the workspace of your choice:
```bash
git clone https://github.com/robotlabor/model-based-robotics.git
```

Open eclipse Modeling (tested with 2020-06 and 2020-09). Ensure the following is installed:
- M2E
- Xtext IDE (you can obtain it from Eclipse Marketplace)
- Xtend

Load the projects. First load the folder as Maven projects (File->Import->Existing Maven Projects), and load projects:
- hu.sze.aut.robot.kinematic.kinematicdsl.parent
- hu.sze.aut.robot.kinematic.kinematicdsl
- hu.sze.aut.robot.kinematic.kinematicdsl.tests
- hu.sze.aut.robot.kinematic.kinematicdsl.ide
- hu.sze.aut.robot.kinematic.kinematicdsl.parent.target
- hu.sze.aut.robot.kinematic.kinematicdsl.parent.ui
- hu.sze.aut.robot.kinematic.kinematicdsl.parent.ui.tests
[!alt_text]()
The following project is available as an Eclipse and a Maven project:
- hu.sze.aut.robotics.robot.kinematic.description.model

Open the project __hu.sze.aut.robotics.robot.kinematic.description.model__. First you need to generate the model elements of this project, so open kinematicmodel.genmodel and generate model elements (Right click on the generator model->Generate Model Code).

Then generate the Xtext ecosystem (Run->Generate KinematicDsl (kinematicdescription) Language Infrastructure). Alternatively, you can start this process with __hu.sze.aut.robot.kinematic.kinematicdsl/src/hu.sze.aut.robot.kinematic/GenerateKinematicDsl.mwe2__ (then Right click/ Run as->MWE2 workflow).

Start eclipse Runtime anytime, to get the text editor and describe robots outputting URDF and SDF. Have fun!