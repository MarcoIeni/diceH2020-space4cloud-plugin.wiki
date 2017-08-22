The final version of **D-SPACE4Cloud** supports the optimization of Hadoop, Spark, and Storm deployments. **D-SPACE4Cloud** uses alternatively SWN and QN models to estimate average MapReduce
and Spark job completion times and Storm applications throughput and cluster utilization, assuming that
the Yet Another Resource Negotiator (YARN) Capacity Scheduler is used.

The optimization model can be applied to both statically partitioned and work conserving mode
clusters, but care should be taken in the interpretation of results. In the former case, the performance
model provides the mean completion time/throughput for every job class. On the other hand, if the
scheduler is configured in work conserving, then the performance metrics we obtain are an approximation
due to possible performance gains when resources are exploited by other classes instead of lying idle.
SWNs and QN models are described in DICE Deliverables D3.4 and D3.8.

**D-SPACE4Cloud** follows the Service Oriented Architecture (SOA) pattern. Its architecture (see
Figure 1), in fact, encompasses a set of services that can be roughly aggregated in three tiers. The first
tier implements the frontend of the optimization tool in form of a standalone Java web service exposing.
The frontend is in charge of managing several concurrent optimization runs keeping track of the launched
experiments.

[[images/architecture.png]]

_Figure 1: D-SPACE4Cloud three-tier architecture_

The frontend interacts with one or more **D-SPACE4Cloud** backend instances; each instance is a
RESTful Java web service in charge of solving the resource provisioning problem introduced in the
previous section and formulated in Appendix D. Since the optimization process is a time-demanding
operation, the backend has been designed in order to scale horizontally whereas the frontend service is
able to balance the load between the backend services.

Finally, the third tier encompasses a set of third-party utilities providing different services (see DICE
Deliverable D3.8). In particular, the backend makes use of a relational database (through JPA) to store
and retrieve information (e.g., name, memory, number of cores, speed of VM publicly offered by the
considered cloud providers).

## D-SPACE4Cloud Eclipse plug-in
The fist task carried out by the Eclipse plug-in is to provide the user with a simple and intuitive graphical
interface to interact with the optimization engine. In particular, it allows to: i) upload the input files defining
the problem instance to optimize, ii) launch, stop and cancel the optimization process, iii) download
the results of the optimization process.

The main screenshots of **D-SPACE4Cloud** Eclipse plug-in are proposed in Figure 1–Figure 10. The
plug-in implements a five step wizard whose windows change according to the selected technology and
target deployment. In this section we will provide an overview of the plug-in usage when the Spark
technology and public cloud deployment are selected. The complete description is reported in Appendix
B.

In particular, Figure 2 shows the initial window of the **D-SPACE4Cloud**. The project window depicts,
as an example, a Spark application DTSM model. The optimization tool starts pressing button
1.

[[images/plugin/figure1.png]]

_Figure 2: D-SPACE4Cloud Main Window_

In the first step of the wizard (see Figure 3) the user has to specify the number of classes, the DIA
target technology and the deployment (public or private). If the public cloud deployment is selected (see
Figure 4) the user has to specify also if there is an existing long term contract (e.g., Amazon reserved
instances) or not and, in the former case, specify the number of reserved instances. The premium release
of **D-SPACE4Cloud** supports also the use of spot instances (and in this case the fraction, i.e. a number
between 0 and 1, of the cluster capacity to be devoted as spot needs to be specified).

[[images/plugin/figure2.png]]

_Figure 3: Wizard step 1. Selecting DIA technology and target deployment_

[[images/plugin/figure3.png]]

_Figure 4: Public cloud deployment with existing long term contract_

Next (see Figure 5), the user has to specify the optimization alternatives selecting, possibly, multiple
VM types at different providers candidate for the final deployment. For each VM type, the user needs
to select the corresponding DTSM model (see Figure 6) profiled with the service demands expected
when the DIA runs on the candidate VM type. The last input of this step, is the DDSM model (see
Figure 7), which includes the deployment model of the DIA which will be updated by **D-SPACE4Cloud**
with the optimal solution found. Such model can be processed by the DICER tool (see DICE Deliverable
D2.4) to obtain the TOSCA description of the optimal configuration, whose automatic deployment can
be obtained through the DICE delivery service (see DICE Deliverable D5.3).

[[images/plugin/figure4.png]]

_Figure 5: VM type selection and DICE model specification_

[[images/plugin/figure5.png]]

_Figure 6: DTSM selection_

[[images/plugin/figure6.png]]

_Figure 7: DDSM selection_

Note that, in the **D-SPACE4Cloud** premium version, a machine learning model, which is able to
predict the DIA model performance according to its profile characteristics, can be also provided. This
significantly speed-up the optimization process providing a very good initial solution for the local search
procedure.

The next wizard window allows to input the optimization constraints and it is technology specific.
In particular, for Spark and Hadoop MapReduce (see Figure 8), the user can specify the minimum and
maximum number of concurrent users, the DIA end users’ think time and the DIA deadline (job penalty
cost can be specified only on the private cloud case). Note that, for Spark the minimum and maximum
number of users needs to be equal to 1 if JMT and GreatSPN simulation tools are used while dagSim
supports any number.

[[images/plugin/figure7.png]]

_Figure 8: Spark and Hadoop MapReduce optimization constraints_

When also the optimization constraints are specified, the end user can press the Finish button. Then
the window in Figure 9 is shown and the optimization process starts. When the final solution is obtained,
the window in Figure 10 is displayed and the results can be downloaded by pressing the main window
buttons 2 or 3 (according to public or private deployments). Note that, the DDSM model selected in
the previous steps will be automatically updated while additional files or information can de obtained
through the window in Figure 11 like **D-SPACE4Cloud** start time or the cost of the final solution found.
The results window allows also to cancel or restart an optimization process if it failed for any issues and
to download the input files and low level output files used by the backend (file format is discussed in
DICE Deliverable D3.8).

[[images/plugin/figure8.png]]

_Figure 9: D-SPACE4Cloud wizard Finish window_

[[images/plugin/figure9.png]]

_Figure 10: Download Window_

[[images/plugin/figure10.png]]

_Figure 11: Results Window_
