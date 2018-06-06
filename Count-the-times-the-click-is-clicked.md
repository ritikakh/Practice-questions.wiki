class ButtonClick extends React.Component {
  constructor(props) {
    super(props)
    this.state = {
    	count: 0,
    };
  }
  
  getCount() {
  	this.setState((prevState) => {
    	return { count: prevState.count+1 }
    });
  }
  
  render() {
    return (
      <div>
        <button className = "btn btn-primary" onClick={() => this.getCount()}>Clicked {this.state.count} </button>  
      </div>
    )
  }
}

ReactDOM.render(<ButtonClick />, document.querySelector("#app"))



//html
<div id="app"></div>