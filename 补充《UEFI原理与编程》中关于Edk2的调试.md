<div style="vertical-align:top; padding-left:5px">
 
 <div id="wikiheader">
 
 <img width="15" height="15" id="star_img" src="https://ssl.gstatic.com/codesite/ph/images/star_off.gif" style="cursor:pointer" onclick="_CS_toggleStar(this,
 {'scope': 'wiki',
 'user': '_CURRENT_USER',
 'item': 'uefi-programming-guider:No_source_level_debug'
 });">
 
 <span style="font-size:120%;font-weight:bold">No_source_level_debug</span>
 &nbsp;
 <div> 
 
 <i>The solution of "No source level debug".</i>
 
 </div>
 </div>
 </div>
 
 <div id="wikicontent">
 <div class="vt" id="wikimaincol">
 <h1><a name="问题：调试时不能正确加载调试符号"></a>问题：调试时不能正确加载调试符号<a href="#问题：调试时不能正确加载调试符号" class="section_anchor"></a></h1><p>书中讲到了如何利用<tt>_asm int 3 </tt>调试代码。<br> <tt>_asm int 3</tt>需要配合<tt>Nt32Pkg</tt>使用。也就是说通过<tt>Nt32Pkg</tt>编译出的.efi文件才能够调试。<br><br> 如果你带<tt>_asm int 3</tt>语句的工程是通过非<tt>Nt32Pkg</tt>编译出来的（例如<tt>AppPkg</tt>），在<tt>SecMain</tt>模拟器中调试会导致断点停在Image.c文件如下代码中 </p><pre class="prettyprint"><span class="typ">Image</span><span class="pun">-&gt;</span><span class="typ">Status</span><span class="pln"> </span><span class="pun">=</span><span class="pln"> </span><span class="typ">Image</span><span class="pun">-&gt;</span><span class="typ">EntryPoint</span><span class="pln"> </span><span class="pun">(</span><span class="typ">ImageHandle</span><span class="pun">,</span><span class="pln"> </span><span class="typ">Image</span><span class="pun">-&gt;</span><span class="typ">Info</span><span class="pun">.</span><span class="typ">SystemTable</span><span class="pun">);</span></pre><p>同时在模拟器控制台你会看到<br> <tt> WARNING: No source level debug</tt> </p><h1><a name="解决方案"></a>解决方案<a href="#解决方案" class="section_anchor"></a></h1><p>在.inf文件中添加如下代码 </p><pre class="prettyprint"><span class="pun">[</span><span class="typ">BuildOptions</span><span class="pun">]</span><span class="pln"><br>&nbsp; MSFT</span><span class="pun">:</span><span class="pln">DEBUG_</span><span class="pun">*</span><span class="pln">_IA32_DLINK_FLAGS </span><span class="pun">=</span><span class="pln"> </span><span class="str">/EXPORT:InitializeDriver=$(IMAGE_ENTRY_POINT) /</span><span class="pln">ALIGN</span><span class="pun">:</span><span class="lit">4096</span><span class="pln"> </span><span class="pun">/</span><span class="pln">FILEALIGN</span><span class="pun">:</span><span class="lit">4096</span><span class="pln"> </span><span class="pun">/</span><span class="pln">SUBSYSTEM</span><span class="pun">:</span><span class="pln">CONSOLE</span></pre>
 </div>
 </div>
 </div>