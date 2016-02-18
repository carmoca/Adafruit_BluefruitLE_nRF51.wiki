For the fastest data rates (~800 bytes/second), I discovered this works well:

    m_ble.sendCommandCheckOK("AT+GAPINTERVALS=8,15,25,500");