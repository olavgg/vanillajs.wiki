So we have come so far to implement a table, and now we want to add manipulations to it.

# Implementing the add book button

Lets start with the simple stuff first. Adding an add new book button.

## Create the button element
In the BooksTable class in the buildDOMElements() method we add the code for the button:
```javascript
        buildDOMElements() {
		this.tableElement = document.createElement('TABLE');

		this.tableHeaderElement = this.tableElement.createTHead();

		// There is no createTBody function
		this.tableBodyElement = document.createElement('TBODY');
		this.tableElement.appendChild(this.tableBodyElement);

		// Add book button element
		this.createBookBtnElement = document.createElement('BUTTON');
		this.createBookBtnElement.textContent = "Create Book";
	}
```
We also need to add it to the render() method:
```javascript
	render(){
		this.renderHead();
		this.renderBody();

		this.containerElement.innerHTML = "";
		this.containerElement.appendChild(this.tableElement);

		// Append add book button element to the container
		this.containerElement.appendChild(this.createBookBtnElement);
	}
```

Thats it! Now you should see the book button when you refresh:
![books table with btn](https://raw.githubusercontent.com/olavgg/vanillajs/master/images/books_table_with_add_btn.png)

## Create the eventlistener
But we also need to implement functionality for the button. It needs an [eventlistener](https://developer.mozilla.org/en-US/docs/Web/API/EventListener)

Lets start with some code refactoring where we move the creation of add book button element to its own method.
```javascript
	buildDOMElements() {
		this.tableElement = document.createElement('TABLE');

		this.tableHeaderElement = this.tableElement.createTHead();

		// There is no createTBody function
		this.tableBodyElement = document.createElement('TBODY');
		this.tableElement.appendChild(this.tableBodyElement);

		this.buildAddBookBtn();
	}

	buildAddBookBtn(){
		// Add book button element
		this.createBookBtnElement = document.createElement('BUTTON');
		this.createBookBtnElement.textContent = "Create Book";

		const showCreateBookModalFn = (e) => {

		};

		this.createBookBtnElement
			.addEventListener('click', showCreateBookModalFn);
	}
```