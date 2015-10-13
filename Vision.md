The Envisioned Language has a Perl like syntax.

Classes are packages, like in perl. Unlike perl, dream will have a "ClassLoader".

```
package Point;
use base dream::lang::Object;
use implements dream::api2d::IPoint;

field $x;
field $y;

sub clear {
    shift $self;
    $self->x = 0;
    $self->y = 0;
}

sub k = {
	shift $this,$e;
}

sub set_to {
    shift $self,$x,$y;
    $self->x = $x;
    $self->y = $y;
}

```