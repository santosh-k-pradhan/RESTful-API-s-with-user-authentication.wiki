## URL
http://localhost:8080/api/authenticate

## HEADER
Content-Type application/json

## METHOD
POST

## REQUEST PAYLOAD
{ "name": "pradhsa", "password": "mypass" }

## RESPONSE
{
    "success": true,
    "token": "JWT eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJfaWQiOiI1YjdmZTBlMzc2MmYyYmQ4MzUyZWE0ZGMiLCJuYW1lIjoic2twIiwicGFzc3dvcmQiOiIkMmIkMTAkUFZvWEN4c3RjNHlvOWV0VmRFdFpnZWRpdkdieUNRWnFIOEEzdTZNajllTFVnYU9vMWgxeUsiLCJfX3YiOjB9.yLf5dH0CAfLY5pDZFUx2DqWJWqmE52J69AI6tlsGUCM"
}