	$ find . -name "Versions" | xargs -I {} rm -r {}
	$ sudo find . -name "*.*" | sed "s/^\(.*\)$/\"\1\"/" | xargs grep sales