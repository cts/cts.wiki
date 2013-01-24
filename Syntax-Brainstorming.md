## Idea 1: Python

    relation(head, tail, arg1=val1, arg2=val2)

## Idea 2: CSS

    head {
      relation: tail;
      relation-arg1: val1;
      relation-arg2: val2;
    }

## Idea 3: CSS with Property-Value List

    head {
      relation: tail {
        arg1: val1;
        arg2: val2;
      }
    }

## Note: The above CSS-like ones support nesting

As long as we are clear that ambiguous cases are interpreted as relations, not selectors.

    head-outer-selector {
      wrap: http://www.template.com/template; 
      inner-selector-1 {
        relation1: tail1;
        relation1: tail2;
      }
    }

      
      