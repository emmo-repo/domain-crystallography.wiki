Jesper, Emanuele and James discussed how to put a unit cell into our ontology. Please see the Miro board, and here is my understanding of what we've done:

`CIFUnitCellStructure` is essentially the digital contents of the `CELL` category in CIF, that is cell lengths and angles. A `UnitCell` is the corresponding model, and the defining property of a real-world crystal is that it has `UnitCell` as a property. Note that a unit cell diagram (far right) is an alternative way of presenting unit cell information.

**TODO:** distinguish periodic and aperiodic crystals based on dimensionality of the unit cell.

We then thought about how to work with the atomic contents. The conclusion was that an `AtomSite` class (not on Miro board at present) would be the name of the model class, and it would represent everything in the CIF `ATOM_SITE` category. In this way there is no need to create a very granular ontology underneath the Sign branch. Instead, the Data branch would contain all of the information about the atomic sites, and be available for queries. Emanuele has added notes explaining this.

Note the `CrystalCell` green box was experimental, as a way of showing how it might look if you could actually observe single unit cells, rather than just model them.