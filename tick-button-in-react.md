class Test extends React.Component {
  constructor(props) {
    super(props)
    this.state = {
    	seconds: 0,
    };
    
    this.resetTheTimer = this.resetTheTimer.bind(this);
  }
  
  componentDidMount() {
  	setInterval(() => {
    	this.setState(prevState => ({
      	seconds: ++prevState.seconds
      }))
    }, 500)
  }
  
  resetTheTimer() {
  		this.state.seconds = -1
  	}
  
  render() {
    return (
      <div>
        <div>Tick Time: {this.state.seconds}</div>
        <div>
          <button className = "btn" onClick={this.resetTheTimer}>reset</button>
        </div>
      </div>
    )
  }
}

ReactDOM.render(<Test />, document.querySelector("#app"))