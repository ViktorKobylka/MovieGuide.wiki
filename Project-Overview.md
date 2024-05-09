## Movie Guide Overview
### Main Page
This page is divided on 5 sections.
1. First section contains the name of the app.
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
4. Fourth section includes 
```
              <ion-col size="6">
                <ion-button class="buttonMovies" shape="round" (click)="getRandomMovie()">Get random movie</ion-button>
              </ion-col>
              <ion-col size="6">
                <div id="randomMovie">{{ RandomMovieTitle }}</div>
              </ion-col>
```