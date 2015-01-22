Parent page: [[Linux]]

##Replacing
	
    cat $path/temp/pray1.txt | sed "s/<tr>.*html>//" > $path/temp/pray2.txt
    ls *[^0-9].zip | sed "s/.zip//" | xargs -I {} cp {}-8.zip {}-9.zip
    cat pic1.txt | sed "s/$/[\/IMG]/" | sed "s/^/[IMG]/"

##back reference

    $ sudo find . -name "*.*" | sed "s/^\(.*\)$/\"\1\"/" | xargs grep sales

##Editing a file

    sed -i "s/CAAnimation.h/CABase.h/" CABase.h
    ls *.* | xargs -I {} sed -i "s/ Free Software Foundation, Inc/, Ayesha Lor/" {}
    ls *.h | xargs -I {} sed -i "s/#include <CoreGraphics\/\([^>]*\)>/#import \"\1\"/" {}
    ls *.m | xargs -I {} sed -i "s/#import <UIKit\/\([^>]*\)>/#import \"\1\"/" {}
    ls *.m | xargs -I {} sed -i "s/#import \"\([^>]*\)\"/#import <UIKit\/\1\>/" {}
    ls *.mediawiki | xargs -I {} sed -i "s/\[\([^@]*\)\](\([^)]*\))/[\2 \1]/g" {}

##Printing matches

* Specific line number:
    cat res/prayer-${MONTH}.txt | sed -n "${DAY}p"

* Printing specific pattern:
    cat file | sed -n 's/pattern/&/p'

* Printing range of matched lines:
    cat file | sed -n '/<div class="list li-picturegallery/,/<h3 class="title">/p'
