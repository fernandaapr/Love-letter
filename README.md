<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Love Letter 💌</title>
<style>
body {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    background: pink;
    margin: 0;
    font-family: Arial, sans-serif;
}
.envelope {
    position: relative;
    width: 300px;
    height: 200px;
    background: white;
    border: 2px solid #ccc;
    cursor: pointer;
    overflow: hidden;
}
.flap {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100px;
    background: white;
    border-bottom: 2px solid #ccc;
    transform-origin: top;
    transition
