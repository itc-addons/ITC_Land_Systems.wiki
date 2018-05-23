# AWC 305 Nyx COBRA

**Header:** cobra

## Receiving

### getData

Used to receive all current shell tracking data from the CORBA system.

**target:** origin

**return type:** returnCobraData

**return data**: [origins, engagements, activeShells]

## Broadcasting

### shellDetected

Broadcasts whenever COBRA detects a mortar shell.

**target:** 0000

**data:** [impactPoint, TOF]

# COBRA Siren

**Header:** siren

## Receiving
