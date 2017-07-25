**Existing Schema Drawn Upon**:

**`MODS`**  
Metadata Object Description Schema (MODS) is an XML-based bibliographic description schema. The Library of Congress developed MODS to provide a middle way between the complex MARC and simple Dublin Core schema. It is usually used for published items like printed items and audiovisual materials. For our collection items, MODS provides much of the framework upon and elements around which we built our own schema.

**`VRA CORE`**  
The Visual Resource Association created its VRA Core XML metadata schema to describe two- and three-dimensional architecture and artwork images. VRA Core is based partly on Dublin Core model. For the purposes of our collection, this schema has elements that are useful for describing artwork and installations. 

**Original Contributions to Schema:**

We have also introduced three local elements that draw upon existing metadata schema.

`material`: 

We are adapting the VRA Core element `material` to suit our collection items. We are introducing a Boolean type of controlled vocabulary that better describes the types of material out of which our items are made, specifically a binary of "trash" or "not trash" to delineate between entities made of found objects and entities about found objects. It will be helpful for users to be able to search by this kind of material type to discover items in our collection.

`themes`: 

As we used Library of Congress subject headings (LCSH) in other schemas, like MODS, we began to think about how to describe the themes of our objects, particularly artwork. However, we ultimately decided not to draw upon LCSH to create our vocabulary, as we found that the themes we wanted to encapsulate were too specific or not updated enough as they are in LCSH. As with the `material` element, we are introducing a controlled vocabulary that reflects the items in our collection. Because many of our items are artwork, being able to search by theme will be useful for our users. We decided on a controlled vocabulary because there are so many possible themes and synonyms. Having a controlled list will allow users to be much more efficient in finding what they're looking for, and give them ideas for themes they could look for. 

`access`: 

The nature of the collection items inspired this element. Several items are installations in public or private land or buildings. These items are further restricted by visiting hours. The structure of the element was inspired by the structure of dates in VRA core, which have two sub-elements, Earliest Date and Latest Date. We are organizing our hours with the same structure, with a Start Hour and an End Hour. 