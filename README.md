to create strapi project run command below
npx create-strapi-app@latest
to run it use command npm run dev
to connect strapi cloudinary with strapi media 
goto strapi cloudinary website
products -> strapi market
search for cloudinary
useful links -> npm
run this command 
npm i @strapi/provider-upload-cloudinary
follow thw odcumentation
then go to cloudinary website login
get ev content like api keys
strapi media is connected with cloudinary
DATABASE_SSL=true
and add all required credientials and change sqlite to postgres and run the comaand
npm install pg --save