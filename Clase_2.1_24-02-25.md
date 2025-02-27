2 de abril sysbench siege ob 
                      | lb |
            /            |               \
           v             v                v
| world press |    | wordpress |    | wordpress |
         \                |               /                
           v              v              v
                      |  lb |   _haproxy_
            /            |               \
           v             v                v
| maria db |        | maria db |     | maria db \