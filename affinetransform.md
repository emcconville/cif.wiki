# Affine Transform

A string representing a common transform function.

## Example Functions

                    matrix(m11,m12,m21,m22,tX,tY)
                    rotate(D)
                    rotate(D,X,Y)
                    scale(X)
                    scale(X,Y)
                    translate(X,Y)


## Example Usage

    cif CIAffineTile -inputImage input.png \
                     -inputTransform 'scale(15,5)' \
                     -outputImage output.png

- - -

*Next:* [Color >](color)