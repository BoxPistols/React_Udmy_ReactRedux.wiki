```js
class App extends React.Component {
  constructor(props) {
    super(props);
    this.message = 'World';
    this.name = {name: ""}
  }
  
  render() {

    const array = [0,1,2,3];
    // console.log(array);
    const newArray = array.map((output, index) => {
      return `${index}番目は${output}だよ`
    });
    // console.log(newArray);
    document.write(newArray);
    
    const array2 = ["真弓","掛布","バース","岡田"];
    console.log(array2);
    
    const newArray2 = array2.map((val, index) =>{
      return `${index+2}番:${val} `
    });
    document.write(newArray2);
    
 
    return (<h1>Hello {this.message} {this.props.name}</h1>);
  }
}
ReactDOM.render(<App name="Everyone!"/>, window.root);



```