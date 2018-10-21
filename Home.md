In this App I added:
* Material UI Grid: https://material-ui.com/layout/grid/
* Draggable elements: http://mzabriskie.github.io/react-draggable/example/

Basic example:
<pre>
<div className={styles.root}>
			<Grid container>
				<Draggable>
					<Grid item>
						<div className="weatherLocationCont">
							<Location city={city}/>
							<WeatherData data ={data}/>
							<button onClick={this.handleUpdateClick}>Actualizar</button>
						</div>
						<div className="weatherLocationCont">
							<Location city={city}/>
							<WeatherData data ={data}/>
							<button onClick={this.handleUpdateClick}>Actualizar</button>
						</div>
					</Grid>
				</Draggable>
				<Draggable>
					<Grid item xs>
						<Paper className={styles.paper}>xs</Paper>
					</Grid>
				</Draggable>
				<Draggable>
					<Grid item xs>
						<Paper className={styles.paper}>xs</Paper>
					</Grid>
				</Draggable>
			</Grid>
		</div>
</pre>