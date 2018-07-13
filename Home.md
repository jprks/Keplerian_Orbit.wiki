### Keplerian_Orbit Purpose and Inputs

This script's purpose is to calculate the necessary change in velocity to transfer from a circular orbit, at a specified altitude, to a keplerian reentry orbit for Earth. The inputs for the script are;

1. Satellite Mass - [kg]
2. Altitude - [m]
3. Entry Angle - [deg]

The output of the code is a 2D figure that shows the Earth, with an atmosphere set at the Karman line, the reentry orbit, the entry velocity, and the necessary change in velocity to achieve that orbit from the initial orbit. 

## Mathematics & Code Process

The code begins with the inputs and moves to allocating memory for the matrices. Then it moves on to calculating the intercept conditions. The FOR loop iterates the arguement of periapsis from the center of the Earth to the surface. For each iteration it calculates the semimajor axis,

**a = 1/2(r_p + r_a)**

then the eccentricity,

**e = (r_a - r_p)/(r_a + r_p)**

From there it calculates the intersect angle and flight path angle. 

**theta intercept = acos(1/e (a (1 - e^2)/r_atmos - 1))**

**gamma = atan(e sin(theta intercept)/(1 + e cos(theta intercept)))**

It then finds the entry angle and the index that matches the desired value, found from the inputs. The angular momentum is calculated by using this equation,

**h = sqrt((mu) a (1 - e^2))**

Then the geometry of the keplerian orbit is found using the following equation,

**r = a(1 - e^2)/(1 + e cos(angle))**

The flight path is found,

**flight path = atan(e sin(angle)/(1 + e cos(angle)))**

There are two components of the orbital velocity, the radial and perpendicular. They are found using these two equations;

**v_r = (mu/h) e sin(angle)**

**v_p = mu/h (1 + e cos(angle))**

These values are stored in a orbital velocity matrix and the magnitude is found for each index. 

The entry velocity is calculated:

**entry velocity = sqrt(((mu/h)e sin(entry intersect angle))^2+(mu/h (1 + e cos(entry intersect angle)))^2)**

Then the difference between the velocity at apoapsis and circular velocity is the necessary change in velocity to de-orbit the satellite to achieve the specified entry angle.

## Output

At the end of the script it will output, in the command window;

_The entry velocity is ________ m/s with an angle of 5 deg from the local horizon._

_The necessary change in velocity to de-orbit the satellite is ________ m/s._

And a figure will plot the geometry of the keplerian orbit with the earth for visual reference.