Here are some initial exercises to try:

* Just get [started](https://github.com/Cmich-Nucleosynthesis-Workshop/webnucleo-astrohackathon-2020/wiki/Before-you-start)!
* Make some graphs and movies of your initial calculation with [wnutils](http://wnutils.readthedocs.io). See the tutorials.
* Make a [flow diagram](https://github.com/mbradle/docker_graph_flows/blob/master/README.md) of your initial calculation.  Play with the inputs to the graph flow maker (node shape, arrow colors, etc.)
* Select a subset from the input network (my_net.xml) using [select_network_by_text.py](https://gist.github.com/mbradle/a9db4cf76436524b73d2bcf9ea998f2b) and try running with the limited network.  Compare execution times.
* Build and run a docker image with a different [master.h](https://github.com/Cmich-Nucleosynthesis-Workshop/webnucleo-astrohackathon-2020/wiki/Build-a-docker-image-with-a-different-master.h).
* Modify reaction rates for the initial calculation.  For example, increase all (n,gamma) reaction rates by a factor of 100 by adding the line

     --rate_mod "{[.]; [reactant = 'n' and product = 'gamma']; 100}"

to your run.rsp file.
