<h1><a id="user-content-rtmp-handshake" class="anchor" href="#rtmp-handshake" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>RTMP Handshake</h1>

<p>rtmp 1.0规范中，指定了RTMP的握手协议：</p>

<ul>
<li>c0/s0：一个字节，说明是明文还是加密。</li>
<li>c1/s1: 1536字节，4字节时间，4字节0x00，1528字节随机数</li>
<li>c2/s2: 1536字节，4字节时间1，4字节时间2，1528随机数和s1相同。
这个就是srs以及其他开源软件所谓的simple handshake，简单握手，标准握手，FMLE也是使用这个握手协议。</li>
</ul>

<p>Flash播放器连接服务器时，若服务器只支持简单握手，则无法播放h264和aac的流，可能是adobe的限制。adobe将简单握手改为了有一系列加密算法的复杂握手（complex handshake） ，详细协议分析参考<a href="http://blog.csdn.net/win_lin/article/details/13006803">变更的RTMP握手</a></p>

<p>下表为总结：</p>

<table>
<thead>
<tr>
<th>方式</th>
<th>依赖库</th>
<th>播放器</th>
<th>客户端</th>
<th>SRS</th>
<th>用途</th>
</tr>
</thead>
<tbody>
<tr>
<td>Simple<br>标准握手<br>简单握手</td>
<td>不依赖</td>
<td>vp6+mp3/speex</td>
<td>所有</td>
<td>支持</td>
<td>编码器，譬如FMLE，FFMPEG<br>srs-librtmp（两种都支持，推荐用Simple）</td>
</tr>
<tr>
<td>Complex<br>复杂握手</td>
<td>openssl</td>
<td>vp6+mp3/speex<br>h264+aac</td>
<td>Flash</td>
<td>支持</td>
<td>主要是Flash播放器播放H264+aac流时需要，<br>其他都不需要</td>
</tr>
</tbody>
</table>

<p>播放器(Flash Player): Flash播放器支持的编码。</p>

<p>备注：SRS编译时若打开了SSL选项（--with-ssl），SRS会先使用复杂握手和客户端握手，若复杂握手失败，则尝试简单握手。</p>