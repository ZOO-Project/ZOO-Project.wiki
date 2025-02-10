# ZOO-Community _@_ GSoC _with_ OSGeo

We are floating the project ideas for [ZOO-Project](https://github.com/ZOO-Project/ZOO-Project) on this wiki. The project ideas are explained in detail below:

_Idea(s):_

## **ZOO-Project**

1. ### Migrating and updating the existing CWL runners

Duration - 150 hrs

The [ZOO-Project-DRU](https://artifacthub.io/packages/helm/zoo-project/zoo-project-dru) is a server implementation of the OGC API - Processes - Part 1: Core Standard and the OGC API - Processes - Part 2: Deploy, Replace, Undeploy draft specification. To enable the execution of processes resulting from deploying an Earth Observation Application Package encoded in CWL, the ZOO-Project-DRU relies on CWL runners. There are more and more CWL runners. Some are hosted on the [EOEPCA](https://github.com/EOEPCA) repositories for official distribution in the [EOEPCA/EOEPCA+](https://www.eoepca.org) projects; some are on the other organizations. As the project progresses, the code from the different runners may contain generic parts that are repeated in the other runners. The goal of the project is to gather the existing runners under the same organization: the [ZOO-Project](https://github.com/ZOO-Project) and organize the repositories, for being able to have a single entry point for all the runners. The Python code should be updated in such a way that it eases the creation of new runners. The same applies to the service templates that are disseminated from different sources.

**Mentor**: [[Gérald Fenoy](https://www.osgeo.org/member/gerald-fenoy/), [Rajat Shinde](https://www.osgeo.org/member/shinde/), 

**Difficulty**: Moderate

**Pre-requisites**: Python, OGC standards

**Expected Outcome**: ZOO-Project tests suite.

**Idea in Detail**: We are expecting the following deliverables from the project:

-   The selected contributor is expected to propose a way to organize the repositories so that there is a single entry point for all the runners, make the code more generic, potentially by adding abstract classes, and provide documentation on how to create a new runner.

-   The contributor is expected to:

    -    Propose (and demonstrate) a way to efficiently organize the repositories to have a single entry point for all the runners.

    -    Make the code of the runners more generic.

    -    Provide documentation on how to implement a new runner.

List of existing runners:

  - https://github.com/EOEPCA/eoepca-zoo-wes-runner
  - https://github.com/EOEPCA/zoo-argowf-runner
  - https://github.com/EOEPCA/zoo-calrissian-runner

List of existing templates:

  - https://github.com/EOEPCA/eoepca-proc-service-template-wes
  - https://github.com/gfenoy/zoo-argo-wf-proc-service-template
  - https://github.com/EOEPCA/eoepca-proc-service-template
  - https://github.com/eoap/zoo-service-template

The Contributors are encouraged to reach out to[Gérald Fenoy](https://www.osgeo.org/member/gerald-fenoy/) and[  Rajat Shinde](https://www.osgeo.org/member/shinde/) for any queries regarding the test mentioned above. The queries can also be posted to OSGeo SOC mailing list - soc(AT)lists(DOT)osgeo(DOT)org or the [ZOO Project Slack channel](http://zoo-project.slack.com).

_**Apart from this, the best idea is YOUR IDEA. Please feel free to propose your idea and talk about it with us.**_