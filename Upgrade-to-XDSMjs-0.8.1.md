* Basically the call to the XDSM creation has to be triggered by the user once the page is loaded (either you put the init script at the end of the page or you listen to the DOMContentLoaded event if you keep it in head part). 
<pre>
    <script type="text/javascript">
        document.addEventListener('DOMContentLoaded', () => {
            XDSMjs().createXdsm();
        });
    </script>
</pre>

or if you want to configure the display (config) or pass the XDSM data structure (XDSMjs format) via javascript

<pre>
    <script type="text/javascript">
        document.addEventListener('DOMContentLoaded', () => {
            let mdo = {nodes: ..., edges: ...}
            let config = { lalelizer: ..., layout: ... };
            XDSMjs(config).createXdsm(mdo);
        });
    </script>
</pre>

* Assets were renamed, your html file should be modified accordingly : 
    + <code>build</code> directory is renamed <code>dist</code>
    + <code>xdsm.bundle.js</code> becomes <code>xdsmjs.js</code> 
    + <code>xdsm.css</code> becomes <code>xdsmjs.css</code>