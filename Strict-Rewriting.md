The current CRSX runtime always delays function evaluation by creating intermediate function term. For instance, in this rule

    IfSingleton[(#;##), #1, #2] → IfEmpty[##, #1, #2] ;

when IfSingleton is normalized, IfEmpty is automatically delayed. There is no reason for delaying it because all (?) the time when a function is evaluated, it is expected that the top-level evaluated term to be data.