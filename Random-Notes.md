```


my $hello;

my $obj = {}; // or new %;
my $array = []; // or new @;
my $chan = new #;

$arg1:Module::func($arg2) unless $cond;
Module::func($arg1,$arg2) unless $cond;

//------------------------------------------------

my @arr;

sub func {
	my @args;
	@args = ...;
	@$args;
}
func(@arr);

//  ptr_array -> unpack -> call func -> pack -> ptr_array  = inefficient

sub func {
	shift $args;
	@$args;
}
func(\@arr);

// ptr_array -> call func -> ptr_array
/*
$	:	E_TP_SCALAR
@	:	E_TP_ARRAY, E_TP_SEQ
%	:	E_TP_HASH, E_TP_KVSEQ
*/
```