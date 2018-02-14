## Serialize to json

```perl
use JSON;
print to_json($data, { pretty => 1, canonical => 1 } );
```

## Write to file

```perl
use JSON;
my $result = to_json(\%data, { pretty => 1, canonical => 1 } );
open(my $fh, '>', '/var/tmp/result.txt');
print $fh $result;
close $fh;
```

## Dump variable

```perl
use Data::Dumper; warn Dumper($foo);
```

## Install script dependencies

```bash
wget http://beyondgrep.com/ack-2.12-single-file -O ~/bin/ack
wget https://raw.github.com/miyagawa/cpanminus/master/cpanm -O ~/bin/cpanm
perl -c sms.miastoplusa.pl 2>&1 | ack -i "Can't locate ((\w+\/)*(\w+)).pm" --output='$1' | perl -pe "s{/}{::}g" | sudo cpanm
```

## Handle errors

```perl
unless (-e $dest_dir) {
    mkdir $dest_dir or die "Cannot create path $dest_dir: $!";
}
```

## Omit tests

```bash
sudo apt-get install cpanminus
sudo cpanm --notest List::MoreUtils XML::XML2JSON
```
