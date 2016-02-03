<h1><a id="user-content-dvr" class="anchor" href="#dvr" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>DVR</h1>

<p>SRS支持将RTMP流录制成flv文件。</p>

<h2>
<a id="user-content-build" class="anchor" href="#build" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Build</h2>

<p>DVR的编译选项为<code>--with-dvr</code>，关闭DVR的选项为<code>--without-dvr</code>。</p>

<p>参考：<a href="v2_CN_Build">Build</a></p>

<h2>
<a id="user-content-config" class="anchor" href="#config" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Config</h2>

<p>DVR的难点在于写入flv和文件命名，SRS的做法是随机生成文件名，用户可以使用http-callback方式，使用外部程序记录这个文件名，或者改成自己要的文件命名方式。</p>

<p>当然也可以修改SRS代码，这种做法不推荐，c操作文件名比较麻烦。还是用外部辅助系统做会很方便。</p>

<p>DVR的配置文件说明：</p>

<div class="highlight highlight-source-shell"><pre>vhost your_vhost {
    <span class="pl-c"># dvr RTMP stream to file,</span>
    <span class="pl-c"># start to record to file when encoder publish,</span>
    <span class="pl-c"># reap flv according by specified dvr_plan.</span>
    dvr {
        <span class="pl-c"># whether enabled dvr features</span>
        <span class="pl-c"># default: off</span>
        enabled         on<span class="pl-k">;</span>
        <span class="pl-c"># the dvr output path.</span>
        <span class="pl-c"># we supports some variables to generate the filename.</span>
        <span class="pl-c">#       [vhost], the vhost of stream.</span>
        <span class="pl-c">#       [app], the app of stream.</span>
        <span class="pl-c">#       [stream], the stream name of stream.</span>
        <span class="pl-c">#       [2006], replace this const to current year.</span>
        <span class="pl-c">#       [01], replace this const to current month.</span>
        <span class="pl-c">#       [02], replace this const to current date.</span>
        <span class="pl-c">#       [15], replace this const to current hour.</span>
        <span class="pl-c">#       [04], repleace this const to current minute.</span>
        <span class="pl-c">#       [05], repleace this const to current second.</span>
        <span class="pl-c">#       [999], repleace this const to current millisecond.</span>
        <span class="pl-c">#       [timestamp],replace this const to current UNIX timestamp in ms.</span>
        <span class="pl-c"># @remark we use golang time format "2006-01-02 15:04:05.999"</span>
        <span class="pl-c"># for example, for url rtmp://ossrs.net/live/livestream and time 2015-01-03 10:57:30.776</span>
        <span class="pl-c"># 1. No variables, the rule of SRS1.0(auto add [stream].[timestamp].flv as filename):</span>
        <span class="pl-c">#       dvr_path ./objs/nginx/html;</span>
        <span class="pl-c">#       =&gt;</span>
        <span class="pl-c">#       dvr_path ./objs/nginx/html/live/livestream.1420254068776.flv;</span>
        <span class="pl-c"># 2. Use stream and date as dir name, time as filename:</span>
        <span class="pl-c">#       dvr_path /data/[vhost]/[app]/[stream]/[2006]/[01]/[02]/[15].[04].[05].[999].flv;</span>
        <span class="pl-c">#       =&gt;</span>
        <span class="pl-c">#       dvr_path /data/ossrs.net/live/livestream/2015/01/03/10.57.30.776.flv;</span>
        <span class="pl-c"># 3. Use stream and year/month as dir name, date and time as filename:</span>
        <span class="pl-c">#       dvr_path /data/[vhost]/[app]/[stream]/[2006]/[01]/[02]-[15].[04].[05].[999].flv;</span>
        <span class="pl-c">#       =&gt;</span>
        <span class="pl-c">#       dvr_path /data/ossrs.net/live/livestream/2015/01/03-10.57.30.776.flv;</span>
        <span class="pl-c"># 4. Use vhost/app and year/month as dir name, stream/date/time as filename:</span>
        <span class="pl-c">#       dvr_path /data/[vhost]/[app]/[2006]/[01]/[stream]-[02]-[15].[04].[05].[999].flv;</span>
        <span class="pl-c">#       =&gt;</span>
        <span class="pl-c">#       dvr_path /data/ossrs.net/live/2015/01/livestream-03-10.57.30.776.flv;</span>
        <span class="pl-c"># @see https://github.com/simple-rtmp-server/srs/wiki/v2_CN_DVR#custom-path</span>
        <span class="pl-c"># @see https://github.com/simple-rtmp-server/srs/wiki/v2_CN_DVR#custom-path</span>
        <span class="pl-c"># default: ./objs/nginx/html/[app]/[stream].[timestamp].flv</span>
        dvr_path        ./objs/nginx/html/[app]/[stream].[timestamp].flv<span class="pl-k">;</span>
        <span class="pl-c"># the dvr plan. canbe:</span>
        <span class="pl-c">#   session reap flv when session end(unpublish).</span>
        <span class="pl-c">#   segment reap flv when flv duration exceed the specified dvr_duration.</span>
        <span class="pl-c"># default: session</span>
        dvr_plan        session<span class="pl-k">;</span>
        <span class="pl-c"># the param for plan(segment), in seconds.</span>
        <span class="pl-c"># default: 30</span>
        dvr_duration    30<span class="pl-k">;</span>
        <span class="pl-c"># the param for plan(segment),</span>
        <span class="pl-c"># whether wait keyframe to reap segment,</span>
        <span class="pl-c"># if off, reap segment when duration exceed the dvr_duration,</span>
        <span class="pl-c"># if on, reap segment when duration exceed and got keyframe.</span>
        <span class="pl-c"># default: on</span>
        dvr_wait_keyframe       on<span class="pl-k">;</span>
        <span class="pl-c"># about the stream monotonically increasing:</span>
        <span class="pl-c">#   1. video timestamp is monotonically increasing, </span>
        <span class="pl-c">#   2. audio timestamp is monotonically increasing,</span>
        <span class="pl-c">#   3. video and audio timestamp is interleaved monotonically increasing.</span>
        <span class="pl-c"># it's specified by RTMP specification, @see 3. Byte Order, Alignment, and Time Format</span>
        <span class="pl-c"># however, some encoder cannot provides this feature, please set this to off to ignore time jitter.</span>
        <span class="pl-c"># the time jitter algorithm:</span>
        <span class="pl-c">#   1. full, to ensure stream start at zero, and ensure stream monotonically increasing.</span>
        <span class="pl-c">#   2. zero, only ensure sttream start at zero, ignore timestamp jitter.</span>
        <span class="pl-c">#   3. off, disable the time jitter algorithm, like atc.</span>
        <span class="pl-c"># default: full</span>
        time_jitter             full<span class="pl-k">;</span>
    }
}</pre></div>

<p>DVR的计划即决定什么时候关闭flv文件，打开新的flv文件，主要的录制计划包括：</p>

<ul>
<li>session：按照session来关闭flv文件，即编码器停止推流时关闭flv，整个session录制为一个flv。</li>
<li>segment：按照时间分段录制，flv文件时长配置为dvr_duration和dvr_wait_keyframe。注意：若不按关键帧切flv（即dvr_wait_keyframe配置为off），所以会导致后面的flv启动时会花屏。</li>
<li>time_jitter: 时间戳抖动算法。full使用完全的时间戳矫正；zero只是保证从0开始；off不矫正时间戳。</li>
<li>dvr_path: 录制的路径，规则参考下一章。</li>
</ul>

<p>参考<code>conf/dvr.segment.conf</code>和<code>conf/dvr.session.conf</code>配置实例。</p>

<h2>
<a id="user-content-custom-path" class="anchor" href="#custom-path" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Custom Path</h2>

<p>我们可以自定义DVR的路径和文件名，规则如下：</p>

<ul>
<li>按年月日以及流信息生成子目录。便于做软链，或者避免一个目录的文件太多（貌似超过几万linux会支持不了）。</li>
<li>按日期和时间以及流信息生成文件名。便于搜索。</li>
<li>提供日期和时间，以及流信息的变量，以中括号代表变量。</li>
<li>保留目前的方式，按照时间戳生成文件名，保存在一个文件夹。若没有指定文件名（只指定了目录），则默认使用<code>[stream].[timestamp].flv</code>作为文件名，和目前保持一致。</li>
</ul>

<p>关于日期和时间的变量，参考了GO的时间格式化字符串，譬如2006代表YYYY这种，比较方便：</p>

<pre><code>2006-01-02 15:04:05.999
</code></pre>

<p>DVR支持的变量包括：</p>

<ol>
<li>年：[2006]，将这个字符串替换为年份。</li>
<li>月：[01]，将这个字符串替换成月份。</li>
<li>日：[02]，将这个字符串替换成日期。</li>
<li>时：[15]，将这个字符串替换成小时。</li>
<li>分：[04]，将这个字符串替换成分。</li>
<li>秒：[05)，将这个字符串替换成秒。</li>
<li>毫秒：[999]，将这个字符串替换成毫秒。</li>
<li>时间戳：[timestamp]，将这个字符串替换成UNIX时间戳，单位是毫秒。</li>
<li>流相关变量，参考转码：[vhost], [app], [stream]</li>
</ol>

<p>下面的例子说明了替换方式, url是<code>rtmp://ossrs.net/live/livestream</code>，time是<code>2015-01-03 10:57:30.776</code></p>

<ol>
<li>
<p>没有变量，SRS1.0方式（自动添加<code>[stream].[timestamp].flv</code>作为文件名）：</p>

<ul>
<li>dvr_path ./objs/nginx/html;</li>
<li>=&gt;</li>
<li>dvr_path ./objs/nginx/html/live/livestream.1420254068776.flv;</li>
</ul>
</li>
<li>
<p>按流和年月日分目录，时间作为文件名：</p>

<ul>
<li>dvr_path /data/[vhost]/[app]/[stream]/[2006]/[01]/[02]/[15].[04].[05].[999].flv;</li>
<li>=&gt;</li>
<li>dvr_path /data/ossrs.net/live/livestream/2015/01/03/10.57.30.776.flv;</li>
</ul>
</li>
<li>
<p>按流和年月分目录，日和时间作为文件名：</p>

<ul>
<li>dvr_path /data/[vhost]/[app]/[stream]/[2006]/[01]/[02]-[15].[04].[05].[999].flv;</li>
<li>=&gt;</li>
<li>dvr_path /data/ossrs.net/live/livestream/2015/01/03-10.57.30.776.flv;</li>
</ul>
</li>
<li>
<p>按vhost/app和年月分目录，流名称、日和时间作为文件名：</p>

<ul>
<li>dvr_path /data/[vhost]/[app]/[2006]/[01]/[stream]-[02]-[15].[04].[05].[999].flv;</li>
<li>=&gt;</li>
<li>dvr_path /data/ossrs.net/live/2015/01/livestream-03-10.57.30.776.flv;</li>
</ul>
</li>
<li>
<p>按app分目录，流和时间戳作为文件名（SRS1.0方式）：</p>

<ul>
<li>dvr_path /data/[app]/[stream].[timestamp].flv;</li>
<li>=&gt;</li>
<li>dvr_path /data/live/livestream.1420254068776.flv;</li>
</ul>
</li>
</ol>

<h2>
<a id="user-content-http-callback" class="anchor" href="#http-callback" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Http Callback</h2>

<p>打开<code>http_hooks</code>的<code>on_dvr</code>配置：</p>

<pre><code>vhost your_vhost {
    dvr {
        enabled             on;
        dvr_path            ./objs/nginx/html/[app]/[stream]/[2006]/[01]/[02]/[15].[04].[05].[999].flv;
        dvr_plan            segment;
        dvr_duration        30;
        dvr_wait_keyframe   on;
    }
    http_hooks {
        enabled         on;
        on_dvr          http://127.0.0.1:8085/api/v1/dvrs;
    }
}
</code></pre>

<p>api-server的日志：</p>

<pre><code>[2015-01-03 15:25:48][trace] post to dvrs, req={"action":"on_dvr","client_id":108,"ip":"127.0.0.1","vhost":"__defaultVhost__","app":"live","stream":"livestream","cwd":"/home/winlin/git/simple-rtmp-server/trunk","file":"./objs/nginx/html/live/livestream/2015/1/3/15.25.18.442.flv"}
[2015-01-03 15:25:48][trace] srs on_dvr: client id=108, ip=127.0.0.1, vhost=__defaultVhost__, app=live, stream=livestream, cwd=/home/winlin/git/simple-rtmp-server/trunk, file=./objs/nginx/html/live/livestream/2015/1/3/15.25.18.442.flv
127.0.0.1 - - [03/Jan/2015:15:25:48] "POST /api/v1/dvrs HTTP/1.1" 200 1 "" "SRS(Simple RTMP Server)2.0.88"
</code></pre>

<p>更多HTTP回调的信息，请参考 <a href="v2_CN_HTTPCallback">HttpCallback</a></p>

<h2>
<a id="user-content-bug" class="anchor" href="#bug" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Bug</h2>

<p>关于DVR的bug：</p>

<ul>
<li>文件名规则：<a href="https://github.com/simple-rtmp-server/srs/issues/179">#179</a>
</li>
<li>DVR时HTTP回调：<a href="https://github.com/simple-rtmp-server/srs/issues/274">#274</a>
</li>
</ul>

<h2>
<a id="user-content-reload" class="anchor" href="#reload" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Reload</h2>

<p>改变dvr配置后reload，会导致dvr重启，即关闭当前dvr文件后重新应用dvr配置。</p>