If you set up an OpenVPN server and multiple static clients, you may wish for them to see and talk to each other. 
By default this is not possible, but you can enable it by uncommenting this line in the server.conf file on the server:

change
`;client-to-client`
to
`client-to-client`
then
`sudo service openvpn restart`

