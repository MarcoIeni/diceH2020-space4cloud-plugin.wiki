In this page we provide detailed documentation for the **D-SPACE4Cloud** Optimisation plug-in for Storm technology. As
discussed the [[Getting-Started|Getting-Started]] page, the plug-in implements a five step wizard whose windows change according to
the selected technology and target deployment.

The Getting-Started page provides an overview of the plug-in usage when the Spark technology and public cloud
deployment are selected. In this section, we report the description of the windows specific for the private
deployment and Storm technology.

The optimization wizard start pressing button 1 in Figure 1 or alternatively
selecting the entry **Optimization Wizard** from the menu reported Figure 2.

[[images/plugin/figure1.png]]

_Figure 1: D-SPACE4Cloud three-tier architecture_

[[images/usage/figure1.png]]

_Figure 2_

In case of private deployment, the end user needs to specify the characteristics of the physical infrastructure
available and of the VM types which are in use. In particular **D-SPACE4Cloud** assumes
that the physical cluster is homogeneous and allows to specify the characteristics of the physical servers
(in terms of number of CPUs, memory available, and cost). Pressing the button Add new configuration
(see Figure 3) then the user can specify the configuration of the VM types in use. As for the public
cloud deployment, multiple configurations can be specified (see Figure 4) and selected as candidate
deployment in the following steps of the wizard. In particular, VMs are described in terms of virtual
CPUs number, memory and expected hourly costs (which of course depends on the characteristics of the
underlying hardware and can be estimated by relying on industry benchmarks).

[[images/usage/figure2.png]]

_Figure 3: Wizard step 2. Specifying private deployment (physical servers)_

[[images/usage/figure3.png]]
[[images/usage/figure4.png]]
[[images/usage/figure5.png]]

_Figure 4: Wizard step 2. Specifying VM type characteristics_

Finally, if Storm is selected as DIA reference technology, then the **D-SPACE4Cloud** allows to specify
as constraint in step 3 the cluster utilization (a number between 1 and 100) through the window
reported in Figure 5.

[[images/usage/figure6.png]]

_Figure 5: Wizard step 2. Specifying private deployment (physical servers)_

All the Optimisation plug-in settings (e.g., simulator to be used, front-end and back-end end-points, path
of the JMT pre-processor needed to transform PNML files for the JMT simulator) can be set through the window shown in Figure 6 which can be accessed through the the Window->Preferences menu selecting afterwards **D-SPACE4Cloud** plug-in.


[[images/usage/figure7.png]]

_Figure 6: D-SPACE4Cloud preferences window_