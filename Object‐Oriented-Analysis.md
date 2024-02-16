[Home](https://github.com/CMPUT301W24T50/AndroidGPT-Pro/wiki) / [Object‐Oriented Analysis](https://github.com/CMPUT301W24T50/AndroidGPT-Pro/wiki/Object%E2%80%90Oriented-Analysis) /

# CRC Cards

## Event

### EventActivity
| Responsibilities                         | Collaborators |
| ---------------------------------------- | ------------- |
| Display details and information about the event. | Event |
|                                               | Database |

### EventEditActivity
| Responsibilities                 | Collaborators |
| -------------------------------- | ------------- |
| Allow organizer to add or delete events. | Event |
|                           | EventControlActivity |

### EventQRCodeActivity
| Responsibilities                              | Collaborators |
| --------------------------------------------- | ------------- |
| Display the unique QRcode generated for the event. | Database |

### EventControlActivity
| Responsibilities                                                         | Collaborators |
| ------------------------------------------------------------------------ | ------------- |
| Send some notifications to attendees if the organizer setted. | DatabaseInteractActivity |
|                                                                 | ProfileControlActivity |
|                                                                        | QRCheckActivity |

## CheckIn

### QRCheckActivity
| Responsibilities                                                    | Collaborators |
| ------------------------------------------------------------------- | ------------- |
| Scan the Event-Specific QR Code.                              | EventQRCodeActivity |
| Use the location and the user’s profile to commit a check in. | LocationGetActivity |
|                                                            | ProfileControlActivity |
|                                                          | DatabaseInteractActivity |

### LocationGetActivity
| Responsibilities                   | Collaborators |
| ---------------------------------- | ------------- |
| Display the map in the fragment. | QRCheckActivity |
| Show users’ location on the map.    |              |
| Initial maps.                      |               |
| Allow Player to zoom in or zoom out the map. |     |
| Return a map location when call.    |              |

### CheckInControlActivity
| Responsibilities | Collaborators |
| ---------------- | ------------- |
|                  |               |

## Profile

### ProfileActivity
| Responsibilities     | Collaborators |
| -------------------- | ------------- |
| Display user profile information. |  |

### ProfileEditActivity
| Responsibilities | Collaborators |
| ---------------- | ------------- |
|                  |               |

### ProfileControlActivity
| Responsibilities | Collaborators |
| ---------------- | ------------- |
|                  |               |

## Database

### DatabaseSecurityActivity
| Responsibilities | Collaborators |
| ---------------- | ------------- |
|                  |               |

### DatabaseInteractActivity
| Responsibilities                            | Collaborators |
| ------------------------------------------- | ------------- |
| Fetch profile from the database.                    | Event |
| Store profile info into the database.             | CheckIn |
| Store the image id of the QR code. | ProfileControlActivity |
