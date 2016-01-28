```
# 
# octree_labeling rewritten
# 
(skel)br@duneyrr:~/sweethome/proj/skel/skel$ git rev-parse HEAD
2607f9506b73367eac0291776e5c579a140feaf3
(skel)br@duneyrr:~/sweethome/proj/skel/skel$ ipython bench.py 
1 loops, best of 3: 1.04 s per loop

#
# Add types to python-style octree_labeling
#
(skel)br@duneyrr:~/sweethome/proj/skel/skel$ git rev-parse HEAD
90b95b95c4317aa19215c11a98f57a62f36995b4
(skel)br@duneyrr:~/sweethome/proj/skel/skel$ !ipy
ipython bench.py 
1 loops, best of 3: 941 ms per loop

#
# cy_ branch, memoryviews everywhere
#
(skel)(skel)br@duneyrr:~/sweethome/proj/skel/skel$ git rev-parse HEAD
78ba315e70e9b69352a483d4aa606514ca87309d
br@duneyrr:~/sweethome/proj/skel/skel$ ipython bench.py 
1 loops, best of 3: 508 ms per loop

#
#  C array for neighbors + memcpy 
#
(skel)br@duneyrr:~/sweethome/proj/skel/skel$ git rev-parse HEAD
5f3d87dbaba81d253f7e95f75a0ead52e9b92b48
(skel)br@duneyrr:~/sweethome/proj/skel/skel$ !ipy
ipython bench.py 
10 loops, best of 3: 167 ms per loop
```
