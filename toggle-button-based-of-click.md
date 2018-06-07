//Code here:

class Toggle extends React.Component {
  constructor(props) {
    super(props)
    this.state = {
    	toggleVal: true
    };
    
    this.toggleUpdate = this.toggleUpdate.bind(this);
  }
  
  toggleUpdate() {
  	this.setState((prevState) => ({
    	toggleVal : !prevState.toggleVal
    }));
  }
  
  render() {
    return (
      <button onClick={this.toggleUpdate}>
         {this.state.toggleVal ? 'ON' : 'OFF'}
       </button>
    )
  }
}

ReactDOM.render(<Toggle />, document.querySelector("#app"))

//html

<div id="app"></div>