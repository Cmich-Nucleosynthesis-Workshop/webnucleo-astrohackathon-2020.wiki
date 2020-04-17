<p>In this exercise, you are going to run a calculation with a trajectory file that specifies the temperature and density as a function of time. &nbsp;To do this, you build a new version of the network code that follows the trajectory.</p>
<p>If you are using docker, follow the instructions at the docker_single_zone GitHub <a href="https://github.com/mbradle/docker_single_zone/blob/master/README.md">website</a>. &nbsp;In particular, follow the steps under the section "Steps to build with a different master.h file". &nbsp;The output will be a docker image called <strong>single_zone:time_t9_rho. &nbsp;</strong>That is different from&nbsp;<strong>single_zone:default. &nbsp;</strong>Compare by typing</p>
<p><strong>docker run -e VAR="--prog hydro" single_zone:default</strong></p>
<p>and</p>
<p><strong>docker run -e VAR="--prog hydro" single_zone:time_t9_rho</strong></p>
<p>If you are using your own installation of the code, go to your single_zone_network directory. &nbsp;Type</p>
<p><strong>cp default/master.h .</strong></p>
<p>Edit single_zone_network/master.h until it looks like the master.h in the Docker instructions. &nbsp;That is, it should have the lines:</p>
<pre><code>#include "hydro/single_zone/trajectory/detail/time_t9_rho.hpp"</code><br /><code>#include "hydro/single_zone/trajectory/hydro.hpp"<br /></code></pre>
<p>in place of&nbsp;</p>
<pre><code> #include "hydro/single_zone/standard/detail/default.hpp"
 #include "hydro/single_zone/standard/hydro.hpp"</code></pre>
<p>Then type</p>
<p><strong>export WN_USER=1</strong></p>
<p><strong>./project_make</strong></p>
<p>Now your single_zone_network code will use a trajectory, not an exponential expansion.</p>
<p>Now get a good trajectory file. &nbsp;We'll use a nova file, called <a href="http://nucnet-tools.sourceforge.net/blog/2013/June/nova_profile_rescaled.txt">nova_profile_rescaled.txt</a>. &nbsp;Download that. &nbsp;Docker users will put that file in&nbsp;<em>work/input. &nbsp;</em>Others can just put that in&nbsp;<em>single_zone_network. &nbsp;</em>Now edit the run.rsp file to read</p>
<pre>--interp_file /input_directory/nova_profile_rescaled.txt
--network_xml /input_directory/data_pub/my_net.xml
--xml_steps 10
--output_xml /output_directory/out.xml
--zone_xml /input_directory/data_pub/Lodders.xml
</pre>
<p><span style="font-size: 12pt;">Non-docker users will replace /input_directory with ../nucnet-tools-code/data_pub and /output_directory with ./ or nothing.</span></p>
<p><span style="font-size: 12pt;">Docker users then run with the command</span></p>
<p><strong>docker run -it -v ${PWD}/work/input:/input_directory -v ${PWD}/work/output:/output_directory -e VAR="@/input_directory/run.rsp" single_zone:time_t9_rho</strong></p>
<p>Non-docker users should be able to run</p>
<p><strong>./single_zone_network @run.rsp</strong></p>
<p>Use wnutils to create plots of t9 vs. time from out.xml that look like those in this <a href="https://sourceforge.net/u/mbradle/blog/2013/06/using-a-thermodynamic-trajectory-file/">blog post</a>.&nbsp;</p>