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