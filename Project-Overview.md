## Movie Guide Overview
### Main Page
This page is divided on 5 sections.
1. First section contains the name of the app.
```
        <ion-col id="name" size-sm="12" size-md="12" size-lg="12">
          Movie Guide for Galway
        </ion-col>
```
2. Second section contains the swiper feature. There are 3 slides which shows unique movie poster. 
```
          <swiper-container realIndex="0" [autoplay]="true" [loop]="true" [slidesPerView]="1">

            <swiper-slide>
              <div *ngIf="ShawsankPoster">
                <img id="posters" [src]="ShawsankPoster" alt="Movie Poster">
              </div>
            </swiper-slide>
            <swiper-slide>
              <div *ngIf="GodfatherPoster">
                <img id="posters" [src]="GodfatherPoster" alt="Movie Poster">
              </div>
            </swiper-slide>
            <swiper-slide>
              <div *ngIf="DarkKnightPoster">
                <img id="posters" [src]="DarkKnightPoster" alt="Movie Poster">
              </div>
            </swiper-slide>
          </swiper-container>
```

3. Third section contains buttons which routes to pages: Girl, Game, Galaxy and Ghost
```
              <ion-col size="6">
                <ion-button class="buttonMovies" shape="round" [routerLink]="['/girl']">Girl</ion-button>
              </ion-col>
              <ion-col size="6">
                <ion-button class="buttonMovies" shape="round" [routerLink]="['/game']">Game</ion-button>
              </ion-col>
            </ion-row>
            <ion-row>
              <ion-col size="6">
                <ion-button class="buttonMovies" shape="round" [routerLink]="['/ghost']">Ghost</ion-button>
              </ion-col>
              <ion-col size="6">
                <ion-button class="buttonMovies" shape="round" [routerLink]="['/galaxy']">Galaxy</ion-button>
              </ion-col>
```
4. Fourth section includes function for user to get random movie. User can get random movie from all movie titles in my app.
```
              <ion-col size="6">
                <ion-button class="buttonMovies" shape="round" (click)="getRandomMovie()">Get random movie</ion-button>
              </ion-col>
              <ion-col size="6">
                <div id="randomMovie">{{ RandomMovieTitle }}</div>
              </ion-col>
```
5. Fifth section includes function to get the nearest cinema to user. Also App saves latest result, so user can know where he/she can go. User needs to change own location to get different cinema. This function can be useful only to people who live in Galway city.
```
              <ion-col size="12">
                <ion-button class="buttonMovies" shape="round" (click)="getGPS()">Check nearest cinema in
                  Gawlay</ion-button>
              </ion-col>
              <ion-col size="12">
                <ion-title>
                  Last nearest cinema is {{ nearestCinema }} 
                </ion-title>
              </ion-col>
```
### Girl/Game/Ghost/Galaxy pages
The idea of these pages is to show movies which contain Girl/Game/Ghost/Galaxy in their names. Example of code from girl page:
```
          <div *ngFor="let movie of movies" class="movieView">
            <img src="{{movie.Poster}}">
            <p>{{movie.Title}}</p>
          </div>
```
### home.page.ts
This file contains methods:
1. GPS detecting, calculation and storing nearest cinema. Firstly, the app gets user's current coordinates. Then the search of nearest cinema appears which is based on comparing user coordinates and coordinates of cinemas in Galway. Finally, we store and show result.
```async ionViewWillEnter() {
    //create storage
    await this.storage.create();
    //get nerest cinema name from our storage
    this.nearestCinema = await this.storage.get('nearestCinema');
  }

  async getGPS() {
    //get gps goordinates
    this.coordinates = await Geolocation.getCurrentPosition();
    this.lat = this.coordinates.coords.latitude;
    this.long = this.coordinates.coords.longitude;
    this.getNearestCinema();
  }

  //method which calculates shortest distance
  public getNearestCinema(): any {
    //check for gps coordinates
    if (this.lat !== undefined && this.long !== undefined) {
      //initialize min distance
      this.minDistance = Infinity;

      //find nearest cinema
      for (const cinema of this.cinemas) {
        const distance = this.calculateDistance(this.lat, this.long, cinema.lat, cinema.lon);
        //update nearest cinema
        if (distance < this.minDistance) {
          this.minDistance = distance;
          this.nearestCinemaName = cinema.name;
        }
      }
      //store nearest cinema
      this.nearestCinema = this.nearestCinemaName;
      this.storage.set('nearestCinema', this.nearestCinemaName);
      return this.nearestCinema;
    }
  }

  //get radians
  rad(deg: number) {
    return deg * (Math.PI / 180);
  }

  public calculateDistance(lat1: number, lon1: number, lat2: number, lon2: number) {
    const R = 6371; //Earth radius in km
    const dLat = this.rad(lat2 - lat1);
    const dLon = this.rad(lon2 - lon1);
    const a =
      Math.sin(dLat / 2) * Math.sin(dLat / 2) +
      Math.cos(this.rad(lat1)) * Math.cos(this.rad(lat2)) *
      Math.sin(dLon / 2) * Math.sin(dLon / 2);
    const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
    const d = R * c;
    return d;
  }
```
2. Fetching movie data. Method getRandomMovie is not used in ngOnInit()
```ngOnInit() {

    //fetch movie data
    this.movieService.GetShawsankData().subscribe(
      (data) => {
        this.ShawsankPoster = data.Poster;
      }

    )

    this.movieService.GetGodfatherData().subscribe(
      (data) => {
        this.GodfatherPoster = data.Poster;
      }

    )

    this.movieService.GetDarkKnightData().subscribe(
      (data) => {
        this.DarkKnightPoster = data.Poster;
      }

    )

  }

  getRandomMovie(): void {
    this.randomMovieGeneratorService.getRandomMovie().subscribe(
      (movieTitle: string) => {
        this.RandomMovieTitle = movieTitle;
      }
    );
  }
```
### girl.page.ts/ghost.page.ts/galaxy.post.ts/game.page.ts 
These files has the same structure. There is only one method which gets unique data from omdbapi. Example of code from girl.page.ts:
```
movies:any=[];

  constructor(private moviesService:MoviesService) { }

  ngOnInit() {
    //get data from omdbapi
    this.moviesService.GetGirlData().subscribe(
      (data)=>{
      this.movies = data.Search;
      }
      );
      
  }
```
### movie-service.service.ts
