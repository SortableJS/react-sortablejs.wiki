### Usage
**v0.x**
```jsx
import React from 'react';
import Sortable from 'react-sortablejs';

class SortableList extends React.Component {
    static propTypes = {
        items: React.PropTypes.array
    };
    static defaultProps = {
        items: []
    };
    state = {
        items: this.props.items
    };

    handleStart(evt) { // Dragging started
    }
    handleEnd(evt) { // Dragging ended
    }
    handleAdd(evt) { // Element is dropped into the list from another list
    }
    handleUpdate(evt) { // Changed sorting within list
    }
    handleRemove(evt) { // Element is removed from the list into another list
    }
    handleSort(evt) { // Called by any change to the list (add / update / remove)
    }
    handleFilter(evt) { // Attempt to drag a filtered element
    }
    handleMove(evt) { // Event when you move an item in the list or between lists
    }
    render() {
        const items = this.state.items.map((val, index) => (
            <li key={index}>List Item: {val}</li>
        ));

        return (
            <div>
                <ul ref="list">{items}</ul>
            </div>
        );
    }
}

const sortableOptions = {
    ref: 'list',
    model: 'items'
};
export default Sortable(sortableOptions)(SortableList);
```

**v1.0**
```jsx
import React from 'react';
import Sortable from 'react-sortablejs';

// Functional Component
const SortableList = ({ items }) => {
    const listItems = items.map((val, key) => (<li key={key} data-id={val}>List Item: {val}</li>));
    const options = {
        // See Sortable options at https://github.com/RubaXa/Sortable#options
    };

    return (
        <div>
            <Sortable
                // Sortable options
                options={options}

                // [Optional] Use ref to get the sortable instance
                // https://facebook.github.io/react/docs/more-about-refs.html#the-ref-callback-attribute
                ref={(c) => {
                    if (c) {
                        sortable = c.sortable;
                    }
                }}

                // [Optional] A tag to specify the wrapping element. Defaults to "div".
                tag="ul"
            >
                {listItems}
            </Sortable>
        </div>
    );
};

SortableList.propTypes = {
    items: React.PropTypes.array
};

export default SortableList;
```