A **CTS Rule** specifies a directed relation between two selectors. `SELECTOR1 ---> SELECTOR2`. The relation is labeled with a name and optional key-value dictionary of arguments. In other words:

    TAIL SELECTOR  -----relation, {key1: val1, key2: val2}-----> HEAD SELECTOR

This document contains sketches of several ways we could represent this.

* **Python-style**

        relation(HEAD, TAIL, arg1=val1, arg2=val2)

  And inline would be

        <div data-cts="relation(this, TAIL, arg1=val1...)" />

  No nesting is possible.

* **CSS-style**

        head {
          relation: tail;
          relation-arg1: val1;
          relation-arg2: val2;
        }

   And inline is the same as CSS-style inline.

   Nesting is the same as CSS-style nesting.

* **CSS-style with Property Value list**

        HEAD {
          relation: TAIL {
            arg1: val1;
            arg2: val2;
          };
        }

   Inline is the same as CSS inline.

   Nesting also remains the same:

        HEAD-OUTER {
          wrap: TAIL-OUTER; 
          HEAD-INNER {
            relation1: TAIL-INNER;
          }
        }

* **Arc-based**

        relation {
          HEAD <- TAIL;
          arg1: val1;
          arg2: val2;
        }

   Inline would be accomplished with a this keyword

       <div data-cts="relation { this <- TAIL; arg1: val1 }" />

   The nice thing about this approach is it makes the directionality explicit. E.g, contrast to:

        relation {
          HEAD -> TAIL;
          arg1: val1;
          arg2: val2;
        }

   Nesting isn't really possible with this approach since the relation, not the HEAD selector, is the part that comes outside of the `{...}` blocks.