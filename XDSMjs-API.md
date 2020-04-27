* <code>XDSM_V1</code>, <code>XDSM_V2</code> constants : class for XDSM v1 or v2 div elements
* <code>XDSMjs(config)</code> where config is a [configuration object](XDSMjs-configuration)
  + <code>createXdsm(xdsmFormat)</code> : create XDSM hierarchy wrt to [xdsmFormat](XDSMjs-JSON-format) 
  + <code>createSelectableXdsm(xdsmFormat, callback)</code> : create single-level selectable XDSM where <code>callback</code> is a function receiving <code>{ fr: _fromNodeId_, to: _toNodeId_ }</code> when a node or a connection is clicked and return a <code>SelectableXdsm</code> which can be updated with <code>updateMdo(xdsmFormat)</code> and <code>setSelection({ fr: _fromNodeId_, to: _toNodeId_ })</code>.
