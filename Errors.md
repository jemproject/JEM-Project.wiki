    Warning: Parameter 3 to plgContentPagebreak::onContentPrepare() expected to be a reference,

It's easy to fix by providing com_eventlist.XXXX to the line. `'onContentPrepare', array ('com_eventlist.XXXX', & $row, & $params, 0));`