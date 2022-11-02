# Front-end Kwaliteitscriteria

## Table of Content
1. [Basic Rules](#Basic-rules)
2. [Naming](#Naming)
3. [Folder Structure](#Folder-structure)
4. [Version Control](#Version-Control)
5. [Clean Code](#Clean-Code)
6. [Styles](#Styles)

### Basic rules
- **Always** use `functional` based components instead of `class` based 
- Code meets acceptance criteria

### JSX
- **Always** use `"` for JSX attributes
- Wrap multi-line JSX in parentheses 
- Remove as much JavaScript from your JSX as possible 

### Tags
- Use self-close tags that have no children
- If your component had multi-line properties, close its tag on a new line


### Naming
- File- and component name need to be identical
- **Always** use `lowerCamelCase` for naming folders  
- **Always** use `PascalCase` for naming files and React components
- All folders, files, variables and classnames are in English

#### CSS naming convention
- Use camelCase

### Folder structure
- Front-end code is in a `src/`directory 
- Within `src/` all React components are inside a `components/` directory 
- Additional files such as stylesheets, tests or static assets are grouped together in subdirections 


### Version Control
- Userstories have their own branch
- Pull requests are reviewed by at least 1 team member

### Clean Code
- Avoid repeating code, components can be reused
- No unnecessary dependencies are installed. 

### Styles
- Avoid inline styles unless necessary

### Consistent HTML properties 
- `key` should be first if required > Values > Event Handlers

### Bronnen
1. (https://github.com/pillarstudio/standards/blob/master/reactjs-guidelines.md)
2. (https://engineering.hmn.md/standards/style/react/)
3. (https://www.freecodecamp.org/news/how-to-write-cleaner-react-code/)
4. (https://airbnb.io/javascript/react/)