<h1><a id="user-content-srs-arch" class="anchor" href="#srs-arch" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>SRS Arch</h1>

<p>SRS最关键是Simple，最简单的方案就是最佳方案；这个文章记录了SRS关键的Simple方案，也就是50%代码完成200%功能，100%代码完成400%功能的要点。</p>

<h2>
<a id="user-content-state-threads" class="anchor" href="#state-threads" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>State Threads</h2>

<p>ST带来的问题简化，在一个状态空间时至少一个数量级；多个状态空间时就是百个数量级，譬如edge回源，http-flv和hstrs。在网络服务器中st的思路是与众不同，也是很巧妙的思路。</p>

<p>SRS是单进程使用epoll进行异步socket操作的高性能服务器，架构和nginx同源（同为非阻塞、异步、单线程），除了nginx是多进程SRS是单进程之外。</p>

<p>SRS没有直接使用epoll进行状态处理，而是使用了协程库state-threads，简称st（详细介绍可以看文章：<a href="http://blog.csdn.net/win_lin/article/details/8242653">高性能、高并发、高扩展性和可读性的网络服务器架构：StateThreads</a>）。</p>

<p>关于setjmp和longjmp，以及为何st必须自己分配stack，参考<a href="http://blog.csdn.net/win_lin/article/details/40948277">st(state-threads) coroutine和setjmp/longjmp的关系</a></p>

<p>关于st如何分配栈，以及进行协程切换，以及协程的生命周期，参考：<a href="http://blog.csdn.net/win_lin/article/details/40978665">st(state-threads)线程和栈分析</a></p>

<p>ST参考：<a href="https://github.com/winlinvip/state-threads">ST</a></p>

<h2>
<a id="user-content-hls-fault-tolerance-backup" class="anchor" href="#hls-fault-tolerance-backup" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>HLS Fault Tolerance Backup</h2>

<p>关于HLS热备，在流媒体中是比较难以处理的一个问题，具体可以参考<a href="https://github.com/simple-rtmp-server/srs/issues/351">hls</a>。所谓HLS热备，是指编码器（它自己可以热备）输出两路相同的RTMP流给两个不同地方的机房的流媒体服务器，然后这两个服务器生成的切片一样，这样任何一个机房宕机都不会影响hls流的生成。</p>

<p>比较典型的做法，是利用ATC时间戳，然后按照指定的规则生成切片。这样两个服务器输出的切片完全一样。</p>

<p>悟空提出了更好的方案，即使用standby方案替代完全热备：</p>

<ol>
<li>编码器输出相同的流给异地机房的两个流媒体服务器，两个服务器之间保持通信。</li>
<li>两个服务器一个时刻只有一个输出HLS切片，另外一个standby。</li>
<li>当另外一个服务器挂掉时，standby的立刻开始切片。</li>
<li>两个服务器的切片都输出到一个存储。</li>
</ol>

<p>这个方案确实很巧妙，使用另外不同的思路解决切片同步的问题。虽然在服务器切换时会有点切片间隙或不同步，但实际上并不会有大的影响。这点点瑕疵，至少简化了几个数量级的难度，是我见过所有HLS热备中最牛逼的一个方案~</p>

<p>这个方案可以加以改进，不依赖存储，不需要服务器做同步，更加简单：</p>

<ol>
<li>编码器输出同样的流给服务器，两台服务器同时切片，并调用http回调。</li>
<li>用GO写一个web服务器，接收回调，并且这两个go服务器之间互相通信。</li>
<li>两个go服务器保持切片同步到两个目录，并且选举出主备服务器和目录。</li>
<li>只有两个go服务器使用主服务器的切片提供服务，即两个go都使用主或备目录服务。</li>
</ol>