<h1>
<a id="user-content-gperf内存和性能分析" class="anchor" href="#gperf%E5%86%85%E5%AD%98%E5%92%8C%E6%80%A7%E8%83%BD%E5%88%86%E6%9E%90" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>GPERF内存和性能分析</h1>

<p>valgrind一个很好用的内存和CPU分析工具，srs由于使用了st(state-threads)，st是基于c函数setjmp和longjmp，valgrind不支持这两个函数，所以srs没法用valgrind分析内存错误和泄漏。</p>

<p><a href="https://code.google.com/p/gperftools">gperf</a>是google用作内存和CPU分析的工具，基于tcmalloc（也是google内存分配库，替换glibc的malloc和free）。好消息是gperf可以用作srs的内存和性能分析。</p>

<p>gperf主要有三个应用：</p>

<ul>
<li>gmc: gperf memory check, 内存检查（泄漏，错误等），参考：<a href="http://google-perftools.googlecode.com/svn/trunk/doc/heap_checker.html">http://google-perftools.googlecode.com/svn/trunk/doc/heap_checker.html</a>
</li>
<li>gmp: gperf memory profile, 内存性能分析（哪个函数内存分配多），参考：<a href="http://google-perftools.googlecode.com/svn/trunk/doc/heapprofile.html">http://google-perftools.googlecode.com/svn/trunk/doc/heapprofile.html</a>
</li>
<li>gcp: gperf cpu profile, CPU性能分析（函数消耗CPU多），参考：<a href="http://google-perftools.googlecode.com/svn/trunk/doc/heapprofile.html">http://google-perftools.googlecode.com/svn/trunk/doc/heapprofile.html</a>
</li>
</ul>

<h2>
<a id="user-content-gmc内存检查" class="anchor" href="#gmc%E5%86%85%E5%AD%98%E6%A3%80%E6%9F%A5" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>gmc内存检查</h2>

<p>使用gmc时，需要将tcmalloc编译进去（或者动态链接），具体参考官方文档。除此之外，必须设置环境变量，gmc才被开启。</p>

<p>SRS开启gmc的方法是：</p>

<ul>
<li>配置时加上gmc：<code>./configure --with-gperf --with-gmc</code>
</li>
<li>编译srs：<code>make</code>
</li>
<li>启动时指定环境变量：<code>env PPROF_PATH=./objs/pprof HEAPCHECK=normal ./objs/srs -c conf/srs.conf</code>
</li>
<li>停止srs，打印gmc结果：<code>CTRL+C</code> 或者发送SIGINT信号给SRS</li>
</ul>

<p>备注：make编译SRS成功后，会打印出这些操作命令。</p>

<p>注意：必须导出pprof环境变量<code>PPROF_PATH</code>，否则函数的地址和符合对应不上</p>

<p>若能打印下面的信息，说明gmc成功启动：</p>

<div class="highlight highlight-source-shell"><pre>[winlin@dev6 srs]$ env PPROF_PATH=./objs/pprof HEAPCHECK=normal ./objs/srs -c conf/srs.conf
WARNING: Perftools heap leak checker is active -- Performance may suffer</pre></div>

<p>gmc的结果：</p>

<div class="highlight highlight-source-shell"><pre>Leak check _main_ detected leaks of 184 bytes <span class="pl-k">in</span> 4 objects
The 4 largest leaks:
Using <span class="pl-k">local</span> file ./objs/srs.
Leak of 56 bytes <span class="pl-k">in</span> 1 objects allocated from:
    @ 46fae8 _st_stack_new
    @ 46f6b1 st_thread_create
    @ 46ea65 st_init
    @ 433f41 SrsServer::initialize
    @ 46e4ca main
    @ 3855a1ec5d __libc_start_main</pre></div>

<p>有的时候gmc显示符号有问题，无法显示函数，那么就直接运行pprof，gmc会有提示，譬如：</p>

<pre><code>pprof ./objs/srs "/tmp/srs.11469._main_-end.heap" --inuse_objects --lines --heapcheck  --edgefraction=1e-10 --nodefraction=1e-10 --gv
</code></pre>

<p>需要改动两个地方：</p>

<ol>
<li>pprof改成<code>./objs/pprof</code>。</li>
<li>去掉--gv，直接进入命令行，然后输入top就可以看到。</li>
</ol>

<p>结果如下：</p>

<pre><code>[winlin@centos6 srs]$ ./objs/pprof ./objs/srs "/tmp/srs.11469._main_-end.heap" --inuse_objects --lines --heapcheck  --edgefraction=1e-10 --nodefraction=1e-10
Using local file ./objs/srs.
Using local file /tmp/srs.11469._main_-end.heap.
Welcome to pprof!  For help, type 'help'.
(pprof) top
Total: 9 objects
       3  33.3%  33.3%        3  33.3% _st_netfd_new /home/winlin/srs/objs/st-1.9/io.c:136
       3  33.3%  66.7%        3  33.3% _st_stack_new /home/winlin/srs/objs/st-1.9/stk.c:78
       2  22.2%  88.9%        2  22.2% st_cond_new /home/winlin/srs/objs/st-1.9/sync.c:158
       1  11.1% 100.0%        1  11.1% SrsPithyPrint::create_ingester /home/winlin/srs/src/app/srs_app_pithy_print.cpp:139
       0   0.0% 100.0%        4  44.4% SrsAsyncCallWorker::start /home/winlin/srs/src/app/srs_app_async_call.cpp:70
       0   0.0% 100.0%        4  44.4% SrsConnection::cycle /home/winlin/srs/src/app/srs_app_conn.cpp:88
       0   0.0% 100.0%        2  22.2% SrsDvr::initialize /home/winlin/srs/src/app/srs_app_dvr.cpp:980
       0   0.0% 100.0%        2  22.2% SrsDvrPlan::initialize /home/winlin/srs/src/app/srs_app_dvr.cpp:570
       0   0.0% 100.0%        2  22.2% SrsHls::initialize /home/winlin/srs/src/app/srs_app_hls.cpp:1214
       0   0.0% 100.0%        2  22.2% SrsHlsMuxer::initialize /home/winlin/srs/src/app/srs_app_hls.cpp:370
</code></pre>

<p>另外，SRS有例子说明如何使用gmc，参考：research/gperftools/heap-checker</p>

<h2>
<a id="user-content-gmp内存性能" class="anchor" href="#gmp%E5%86%85%E5%AD%98%E6%80%A7%E8%83%BD" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>GMP内存性能</h2>

<p>使用gmc时，需要将tcmalloc编译进去（或者动态链接），具体参考官方文档。</p>

<p>SRS开启gmp的方法是：</p>

<ul>
<li>配置时加上gmc：<code>./configure --with-gperf --with-gmp</code>
</li>
<li>编译srs：<code>make</code>
</li>
<li>正常启动srs就开始内存性能分析：<code>rm -f gperf.srs.gmp*; ./objs/srs -c conf/srs.conf</code>
</li>
<li>停止srs，生成gmp分析文件：<code>CTRL+C</code> 或者发送SIGINT信号给SRS</li>
<li>分析gmp文件：<code>./objs/pprof --text objs/srs gperf.srs.gmp*</code>
</li>
</ul>

<p>备注：make编译SRS成功后，会打印出这些操作命令。</p>

<p>若能打印下面的信息，则表示成功启动gmp：</p>

<div class="highlight highlight-source-shell"><pre>[winlin@dev6 srs]$ ./objs/srs -c conf/srs.conf
Starting tracking the heap</pre></div>

<p>内存性能分析的结果如下：</p>

<div class="highlight highlight-source-shell"><pre>[winlin@dev6 srs]$ ./objs/pprof --text objs/srs gperf.srs.gmp<span class="pl-k">*</span>
Using <span class="pl-k">local</span> file objs/srs.
Using <span class="pl-k">local</span> file gperf.srs.gmp.0001.heap.
Total: 0.1 MB
     0.0  31.5%  31.5%      0.0  49.1% SrsConfDirective::parse_conf
     0.0  28.4%  59.9%      0.0  28.4% std::basic_string::_Rep::_S_create
     0.0  27.4%  87.3%      0.0  27.4% _st_epoll_init
     0.0  11.7%  99.0%      0.0  11.7% __gnu_cxx::new_allocator::allocate
     0.0   0.4%  99.5%      0.0  27.9% st_init</pre></div>

<p>另外，SRS有例子说明如何使用gmc，参考：research/gperftools/heap-profiler</p>

<h2>
<a id="user-content-gcp-cpu性能分析" class="anchor" href="#gcp-cpu%E6%80%A7%E8%83%BD%E5%88%86%E6%9E%90" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>GCP-CPU性能分析</h2>

<p>使用gcp时，需要将tcmalloc编译进去（或者动态链接），具体参考官方文档。</p>

<p>SRS开启gcp的方法是：</p>

<ul>
<li>配置时加上gmc：<code>./configure --with-gperf --with-gcp</code>
</li>
<li>编译srs：<code>make</code>
</li>
<li>正常启动srs就开始内存性能分析：<code>rm -f gperf.srs.gcp*; ./objs/srs -c conf/srs.conf</code>
</li>
<li>停止srs，生成gmc分析文件：<code>CTRL+C</code> 或者发送SIGINT信号给SRS</li>
<li>分析gcp文件：<code>./objs/pprof --text objs/srs gperf.srs.gcp*</code>
</li>
</ul>

<p>备注：make编译SRS成功后，会打印出这些操作命令。</p>

<p>性能分析的结果如下：</p>

<div class="highlight highlight-source-shell"><pre>[winlin@dev6 srs]$ ./objs/pprof --text objs/srs gperf.srs.gcp<span class="pl-k">*</span>
Using <span class="pl-k">local</span> file objs/srs.
Using <span class="pl-k">local</span> file gperf.srs.gcp.
Removing _L_unlock_16 from all stack traces.
Total: 20 samples
       8  40.0%  40.0%        8  40.0% 0x00007fff0ea35917
       4  20.0%  60.0%        4  20.0% __epoll_wait_nocancel
       2  10.0%  70.0%        2  10.0% __read_nocancel
       1   5.0%  95.0%        1   5.0% memset
       1   5.0% 100.0%        1   5.0% tc_delete
       0   0.0% 100.0%        5  25.0% 0x00007f9fad927c4f
       0   0.0% 100.0%        2  10.0% SrsBuffer::ensure_buffer_bytes
       0   0.0% 100.0%        5  25.0% SrsClient::do_cycle
       0   0.0% 100.0%        5  25.0% SrsClient::fmle_publish
       0   0.0% 100.0%        1   5.0% SrsClient::process_publish_message</pre></div>

<p>另外，SRS有例子说明如何使用gmc，参考：research/gperftools/cpu-profiler</p>

<h2>
<a id="user-content-同时使用" class="anchor" href="#%E5%90%8C%E6%97%B6%E4%BD%BF%E7%94%A8" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>同时使用</h2>

<p>可以同时开启：</p>

<ul>
<li>gmc和gmp：不支持同时开启。它们使用同一个框架，无法一起运行；参考文档的说明。</li>
<li>gmc和gcp：支持同时开启。检测内存泄漏和测试CPU性能瓶颈。</li>
<li>gmp和gcp：支持同时开启。检测内存瓶颈和CPU性能瓶颈。</li>
</ul>

<p>备注：SRS的configure脚本会检查是否可以同时开启。</p>