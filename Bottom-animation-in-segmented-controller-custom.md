// Segmented controller is not used here
// Three button put in stackView 
// A bottom added as animation

import Foundation
import UIKit
class CustomSegmentedController: UIViewController {
    @IBOutlet weak var bottomAnimationView: UIView!            @IBAction func trendingButtonTapped(_ sender: Any) {        
        print("trending")        
        UIView.animate(withDuration: 0.5) {                    self.bottomAnimationView.transform = CGAffineTransform(translationX: 0, y: 0)                   }    }        @IBAction func breakingButtonTapped(_ sender: Any) {                  print("breaking")                UIView.animate(withDuration: 0.5) {                        self.bottomAnimationView.transform = CGAffineTransform(translationX: self.view.frame.size.width/3, y: 0)
        }    }        @IBAction func followingButtonTapped(_ sender: Any) {        
        print("following")                UIView.animate(withDuration: 0.5) {            self.bottomAnimationView.transform = CGAffineTransform(translationX: (self.view.frame.size.width/3) * 2, y: 0)                        }    }        override func viewDidLoad() {        super.viewDidLoad()        // Do any additional setup after loading the view.                                  }       

}
