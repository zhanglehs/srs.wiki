<h1>
<a id="user-content-gprof性能分析" class="anchor" href="#gprof%E6%80%A7%E8%83%BD%E5%88%86%E6%9E%90" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>gprof性能分析</h1>

<p>SRS支持gprof性能分析。</p>

<h2>
<a id="user-content-srs性能分析" class="anchor" href="#srs%E6%80%A7%E8%83%BD%E5%88%86%E6%9E%90" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>SRS性能分析</h2>

<p>SRS使用gprof分析的步骤如下：</p>

<ul>
<li>配置：<code>./configure --with-gprof</code>
</li>
<li>编译：<code>make</code>
</li>
<li>直接启动即可：<code>rm -f gmon.out; ./objs/srs -c conf/console.conf</code>
</li>
<li>退出SRS：<code>killall -2 srs # or CTRL+C to stop gprof</code>
</li>
<li>生成gprof报告：<code>gprof -b ./objs/srs gmon.out &gt; gprof.srs.log &amp;&amp; rm -f gmon.out</code>
</li>
</ul>

<p>可以打开<code>gprof.srs.log</code>查看性能报告，譬如(<a href="v1_CN_RaspberryPi">raspberry-pi下30个连接的性能数据</a>）：</p>

<div class="highlight highlight-source-shell"><pre>Each sample counts as 0.01 seconds.
  %   cumulative   self              self     total           
 <span class="pl-k">time</span>   seconds   seconds    calls   s/call   s/call  name    
 49.99     39.28    39.28                             writev
  5.42     43.54     4.26                             epoll_ctl
  3.16     46.02     2.48                             <span class="pl-c1">read</span>
  2.41     47.91     1.89   265797     0.00     0.00  SrsProtocol::send_message(ISrsMessage<span class="pl-k">*</span>)
  1.93     49.43     1.52                             __gnu_mcount_nc
  1.82     50.86     1.43                             epoll_wait
  1.67     52.17     1.31       33     0.04     0.42  SrsRtmpConn::playing(SrsSource<span class="pl-k">*</span>)
  1.49     53.34     1.17                             heap_insert
  1.37     54.42     1.08                             heap_delete
  1.31     55.45     1.03                             _st_epoll_dispatch
  0.97     56.21     0.76                             st_writev
  0.84     56.87     0.66                             _st_epoll_pollset_del
  0.71     57.43     0.56   295144     0.00     0.00  SrsProtocol::recv_interlaced_message</pre></div>

<p>注意：性能分析在不同的CPU压力下，不同的流条件，结果都不一样。所以需要在和实际应用较为接近的流码率，客户端连接数，机器型号和配置等等，环境一致的数据给出的报告，才能给改进有参考价值；否则可能改进后发现根本没有用（没有跑那个分支）。</p>

<h2>
<a id="user-content-图形化" class="anchor" href="#%E5%9B%BE%E5%BD%A2%E5%8C%96" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>图形化</h2>

<p>gprof还能图形化，可以将结果绘制成调用图：</p>

<ul>
<li>编译SRS：参考上一节<code>SRS性能分析</code>。</li>
<li>编译图形化工具：<code>(cd 3rdparty/gprof &amp;&amp; bash build_gprof2dot.sh)</code>
</li>
<li>启动服务器（按CTRL+C或者killall -2 srs生成数据）：<code>./objs/srs -c conf/console.conf</code>
</li>
<li>生成gprof数据：<code>gprof -b ./objs/srs gmon.out &gt; gprof.srs.log</code>
</li>
<li>将报表转换为图片：<code>./3rdparty/gprof/gprof2dot.py gprof.srs.log | dot -Tpng -o winlin.png</code>
</li>
</ul>

<p>图片中一眼就能看出性能有问题的函数(<a href="v1_CN_RaspberryPi">raspberry-pi下30个连接的性能数据</a>），参考下图：
<img src="https://camo.githubusercontent.com/014638075884aab729344986062789c8f44f777a/687474703a2f2f77696e6c696e7669702e6769746875622e696f2f7372732e72656c656173652f77696b692f696d616765732f6770726f662d7261737062657272792d70692e706e67" alt="SRS-gprof性能分析图片" data-canonical-src="http://winlinvip.github.io/srs.release/wiki/images/gprof-raspberry-pi.png"></p>

<p>备注：有时候dot会占用N多内存，而且还出不了图片，这个应该是dot的bug。这时候赶快<code>killall -9 dot</code>，不要等了。有可能是因为性能数据太少，一般让SRS的CPU跑高点（5%以上），gprof的数据较多时，不会出现这种情况；若出现了，就重新gprof采样就好了。</p>