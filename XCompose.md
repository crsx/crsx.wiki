To setup xcompose on ubuntu, follow this instructions:

* Install uim with `sudo apt-get install uim`
* Check which inputs you have installed with `im-config -l`. Remove everything except for uim and xim (optional, but recommended)
* Set default input to uim, using `im-config -n uim`
* Add the following lines to /etc/environment:

    GTK_IM_MODULE=uim
    QT_IM_MODULE=uim

Now you are ready to add you own custom .XCompose file in your home directory. Mine looks like this:

    include "/usr/share/X11/locale/en_US.UTF-8/Compose" 
     
    <Multi_key> <minus> <greater>                       : "→" U2192 
    <Multi_key> <p> <p>					: "¶" U00B6  
    <Multi_key> <u> <greater>				: "↑" U2191 
    <Multi_key> <d> <greater>				: "↓" U2193 
    <Multi_key> <bracketleft> <bracketleft>		: "⟦" U27E6 
    <Multi_key> <bracketright> <bracketright>		: "⟧" U27E7 
    <Multi_key> <less> <period>				: "⟨" U27E8 
    <Multi_key> <greater> <period>			: "⟩" U27E9 
    <Multi_key> <ľess> <ľess>				: "«" U00AB
    <Multi_key> <greater> <greater>                     : "»" U00BB
    <Multi_key> <less> <comma>		     		: "⟪" U27EA
    <Multi_key> <greater> <comma>			: "⟫" U27EB
 